# AGENTS.md — Clean Localized String Inspector

## What this is
Unity UPM package (`com.starasgames.unity-clean-localized-string-inspector`) that replaces the default `LocalizedString` inspector with a compact, in-place-editable drawer. Depends on `com.unity.localization` ≥1.5.9. Unity 2022.3+.

## Architecture
- **Runtime** (`CleanLocalizedStringInspector` asmdef): `CleanLocalizedStringAttribute` (PropertyAttribute) + `NameTemplateToken` (constants for key-name templates).
- **Editor** (`CleanLocalizedStringInspector.Editor` asmdef, Editor-only): `CleanLocalizedStringDrawer` (CustomPropertyDrawer) + `LocalizationKeyNameGenerator`.
- **Tests** (`CleanLocalizedStringInspector.Tests` asmdef, Editor-only, `UNITY_INCLUDE_TESTS` define).

## How it works
1. Apply `[CleanLocalizedString(string tableNameOrGuid, int lineCount, string keyNameTemplate)]` to any `LocalizedString` field.
2. The custom drawer shows a `[link/unlink]` toggle, locale label, and the translated value as an editable text field (single-line or multi-line).
3. Typing into an empty field creates a new table entry in the specified table (or the default project string table). The key name is auto-generated from `keyNameTemplate` using tokens like `{PropName}`, `{PropPath}`, `{ObjectName}`, etc.
4. Expanding the foldout reveals Unity's default `LocalizedString` property drawer.
5. If `LocalizationSettings.HasSettings == false`, the drawer renders a warning instead of throwing.

## Key gotchas
- `CleanLocalizedStringDrawer` guards against `LocalizationSettings.HasSettings == false` before any access — `LocalizationSettings.Instance` auto-creates settings, which this package deliberately avoids.
- `CleanLocalizedStringDrawer.IsGuid` and `GuidFromString` are copied from Unity's internal `TableReference.cs` because those methods aren't public. Strings starting with `GUID:` are treated as GUID references.
- The drawer uses `goto EndPropertyLabel` (line 182) to ensure `EditorGUI.EndProperty()` is always called. Do not refactor this without verifying property-begin/end pairing.
- `Samples~` uses the `~` suffix so Unity hides the samples folder from projects that don't explicitly install it (standard UPM convention).

## Testing
Tests live in `Tests/Editor/` and require the Unity Test Runner. Run from Unity via `Window > General > Test Runner`, or via code with `UnityEditor.TestTools.TestRunner.Api`.

## Build & CI
No CI or build scripts. This is a Unity Editor-only package — no player builds needed. Validation is done by opening in the Unity Editor and verifying compilation (`refresh_unity` if using MCP).

## Source tracker note
This repository is already indexed by codebase-memory. Re-index after significant structural changes with:
`index_repository` targeting this repo path.
