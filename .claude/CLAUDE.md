# Settings module

Schema `st`, routes `/st/`, texts `settings.*`, permissions `permission.st.*`, module name `Settings`.
The platform's own features. Today: languages and translations. It implements SharedKernel's `ITranslationStore`.

- No business features here. Identity and access stay in UserAccess. Operational monitors go in a future `Sergin.Administration.Monitoring` module.
- Design: the host repo's `docs/superpowers/specs/2026-11-05-localization-design.md`, decision 20 onwards.

## Embed-only

This repo has no solution file and no props files. It builds only as a submodule at `src/Modules/Administration/Settings/` in a host that also has `src/SharedKernel/` (today Sergin.MeterMinder).

- Build and test through the host's solution.
- Cross-module rules: the host's `.claude/CLAUDE.md` and `docs/architecture/`.
- To compose it, a host adds two `ProjectReference`s (`Sergin.Administration.Settings` and `...Presentation.Blazor`) and `new SettingsModule()`.

## Aggregates

Both are `Audited().Versioned()`. Neither is soft-deletable or scoped.

### Language

`Languages/` in every layer.

- `CultureName` (max 20) is normalised: `FA-ir` becomes `fa-IR`. Refused: unknown cultures, the invariant culture, any English culture.
- `LanguageDisplayName` (max 100).
- `LanguageDirection`: `FromCulture`, `LeftToRight`, `RightToLeft`. `LanguageStatus`: `Draft`, `Published`. Both stored by name.
- `IsRightToLeft` is computed (`Language.ResolveRightToLeft`), never stored.
- Alternate key `CultureName`, unique index `ix_language_culture`.
- Slices: Add, Rename, SetDirection, Publish, Unpublish, Delete, GetById (versioned), GetList.
- Delete is a hard delete. Its translations go with it through the cascading foreign key.
- Writes require `permission.st.languages.manage`. Reads require `permission.st.languages.read`.

### Translation

`Translations/` in every layer.

- Holds `LanguageId`, `TranslationKey` (max 300), `TranslationText` (max 4000), `SourceText` (the catalog default it was translated from).
- Foreign key to `st.language` with `ON DELETE CASCADE`. Unique `ix_translation_language_id_key`. No navigation between the two aggregates.
- Slices: Add, Change, Delete (only an orphan), GetById (versioned), GetList, GetLanguageProgress.
- Writes require `permission.st.translations.edit`. Reads require `permission.st.languages.read`.
- Add and Change store `SourceText` = the catalog's current default.
- Validators: the key must be declared; Add refuses a key already translated; the text is 1-4000 characters; **its placeholders must equal the default's** (code `Text`, `settings.translations.errors.placeholders-differ`).

## Translation list

The list is merged in memory (`TranslationListMerge`): catalog entries × the language's rows. Then the handler filters, searches and pages. Always ordered by key.

| Status | Meaning | Served? |
|---|---|---|
| `Untranslated` | declared, no row | no |
| `Translated` | row matches current default | yes |
| `NeedsReview` | row's `SourceText` differs from current default | yes |
| `Orphaned` | row, no declaration | no |

- Filters: module, category (and below), status, origin (`Ui` shown as "Screens", `Application` as "Messages").
- Progress = (Translated + NeedsReview) / catalog total. Orphans count in neither.

## Translation store and cache

- `SettingsTranslationStore` (`.Infrastructure/Localizations`) replaces SharedKernel's empty store with `services.Replace`, because `AddSerginCore` registers the default first.
- It is a singleton and opens a scope per call.
- **After every save**, a handler refreshes the cache:
  - Language writes call `TranslationCacheRefresher.LanguagesChangedAsync`.
  - Translation writes call `TranslationsChangedAsync(culture)`.
  - If the refresh fails, it logs a warning and invalidates the cache entry. The saved write does not fail.

## Pages

All generated, from `LanguageViewConfiguration` and `TranslationViewConfiguration` in the RCL.

- `/st/languages`: list. `/st/languages/new`: create. `/st/languages/{Id}`: detail.
- Detail: progress card (`LanguageProgressSlot`), Publish/Unpublish (only one shows, by status), a Translations link, Delete, inline Rename, inline direction select.
- `/st/languages/{LanguageId}/translations`: `TranslationGrid` in the `ListBody` slot.
  - A row with no translation sends `AddTranslation`. A row with one loads it versioned and sends `ChangeTranslation`.
  - A stale answer reloads the version and keeps the user's text.
  - Only an orphan offers Delete.
- Nav: Languages, `Order: 300`, in the shared Administration group under the caption "Settings" (`SettingsUiTexts.MenuTitle`).

## Texts

- `.Application.Configurations`: `LanguageTexts` (`settings.languages`) and `TranslationTexts` (`settings.translations`). Field texts, `Singular`, errors, value texts for the enums.
- RCL: `LanguageUiTexts`, `TranslationUiTexts`, `SettingsUiTexts.MenuTitle`. Page-only texts go here.
- `CultureName` error keys: `.Domain/Languages/LanguageErrorKeys.cs`.
- **Declare `Texts(...)` with `Permissions(...)`** in the same configuration. A permission's label key follows the text category; adding `Texts(...)` later moves the keys and orphans stored translations.

## Database

- `SettingsDbContext`, schema `st`. Does not use the outbox.
- One migration, `InitialCreate`. A later change adds a migration after it.
