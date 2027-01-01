# Unity Text Extractor

Extract all the player-visible text from a Unity project into one translation-ready CSV — for **Unity Localization** or **I2 Localization**, your choice at export.

Before a Unity game can be translated, somebody has to find all the text first. It is scattered across scripts, prefabs, scenes, data assets, a half-finished localization table, and external data files. Collecting it by hand takes weeks and still misses strings, which players then screenshot after release as untranslated text. Unity Text Extractor does that extraction step: it scans your project locally on your own computer, exports one CSV, and you send that CSV to a translator or an AI. When the translations come back, you import the CSV into Unity Localization or I2 Localization.

It is a pre-processing and audit tool for Unity Localization and I2 Localization — not a replacement for either, and it does not translate text itself.

**Website:** https://unitytextextractor.tech/ · **中文页面:** https://unitytextextractor.tech/zh

## Watch the demo

[![Unity Text Extractor demo](https://img.youtube.com/vi/LI8JDFXEeyk/hqdefault.jpg)](https://www.youtube.com/watch?v=LI8JDFXEeyk)

## Download v1.3.3

- [**Windows**](https://github.com/xleonmoon-eng/unity-text-extractor/releases/download/v1.3.3/TextExtractor-Windows-v1.3.3.zip)
- [**macOS Apple Silicon (M1-M4)**](https://github.com/xleonmoon-eng/unity-text-extractor/releases/download/v1.3.3/TextExtractor-macOS-arm64-v1.3.3.zip)
- [**macOS Intel**](https://github.com/xleonmoon-eng/unity-text-extractor/releases/download/v1.3.3/TextExtractor-macOS-x64-v1.3.3.zip)
- [**All releases**](https://github.com/xleonmoon-eng/unity-text-extractor/releases/tag/v1.3.3)
- [**itch.io**](https://xleonmoon.itch.io/unity-text-extractor)
- [**Website**](https://unitytextextractor.tech/)

Windows 10/11 (64-bit) and macOS (Apple Silicon and Intel). v1.3.3 fixes the scan statistics line showing numbers in the wrong places. New in v1.3.0: a macOS version, and Godot support — switch the engine to Godot to scan .tscn scenes, .gd scripts and .tres resources, merge your existing CSV translation table, audit strings still missing from it, and export a Godot CSV (keys plus one column per language). It is a desktop app that scans project files directly from disk, so it needs no Unity Editor, installs no plugin into your project, changes nothing in your project, and uploads nothing. It still extracts text when your project has C# compile errors or will not open in the Editor.

## The six sources it scans

1. **C# scripts** — hardcoded strings written directly in code, plus **dynamic text templates**: sentences the game builds at runtime. Interpolated strings like `$"You have {coins} coins"` and `string.Format("Level {0} complete!", level)` are exported as whole templates — `You have {0} coins`, `Level {0} complete!` — with placeholders preserved, file path and line number, so a translator translates the complete sentence pattern with correct word order instead of fragments.
2. **Prefabs** — UGUI `Text` and TextMeshPro `m_Text` content, tooltips, titles, labels and descriptions stored inside `.prefab` files.
3. **Scenes** — player-visible text placed directly on objects in `.unity` scene files, which script-and-prefab searches miss.
4. **ScriptableObject `.asset` files** — data-driven text such as dialogue lines, item names and descriptions, quest text, level names, character names and shop text.
5. **Your existing localization table** — either your existing **Unity Localization String Table CSV** or your existing **I2 Localization LanguageSource table** (see merging below).
6. **External files and custom serialized fields** (deep scan) — dialogue, item and quest text in external JSON, TXT, XML and CSV files your game loads at runtime, plus text fields you defined yourself in your own ScriptableObject classes. Rows found this way are marked in the Type column, and the CSV this tool exported is never scanned back in.

Identical strings are de-duplicated into one row, with every file path and line number where the string appears listed on that row — so each string is translated once.

Text players never see is filtered out: `Debug.Log` / `LogWarning` / `LogError` output, comments, code-like junk strings, attribute strings, and strings passed to `PlayerPrefs`, `Resources.Load` and `GameObject.Find`. The argument of a localization lookup such as `GetLocalizedString(...)` is treated as a localization KEY, not as player-visible text. GameObject names in the Hierarchy are not extracted in the default mode.

## Merging your existing localization table

Already half-localized? You do not start over. The tool merges your existing table with the newly scanned project text:

- **Unity Localization String Table CSV** — existing rows keep their old **KEY** and **Id** exactly as they are, existing translations stay untouched in their correct language column, and the language column order follows the locale order in your Unity Localization Settings.
- **I2 Localization LanguageSource table** — existing terms keep their old **Key** and **Desc** exactly as they are, existing translations stay untouched in their correct language column, and player-visible text that never made it into I2 is appended as new rows ready to become new I2 terms.

In both cases only genuinely new strings are appended as new rows. Existing KEY values are also recognized from dictionary code in your scripts and from localization components in prefabs and scenes (`m_Key`, `m_KeyId`, `m_LocalizationKey`); a string with no existing KEY gets an empty KEY cell — the tool never invents one.

Already-translated text is paired into the correct language column: when your code already pairs a source string with its translations in dictionary mappings or switch statements, each translation lands on that string's single row instead of appearing again as a separate untranslated row.

The scan statistics report how many exported rows came from your existing table and how many are newly found, so you can see how much of the project is already covered.

## Missing-translation audit

For a half-localized project, the audit reports exactly which strings are missing translations in each language, row by row, instead of you hunting empty cells in a spreadsheet. It also catches rows that were silently filled with source-language text, where the CSV looks fully translated but players would actually see the source language.

## Export: Unity Localization or I2 Localization

Before exporting, you choose the format that matches your project. The CSV is written as UTF-8 with BOM so spreadsheet programs open every language correctly.

**Unity Localization format**

Columns: `Key, Id, Language(locale)` — one language column per language, named in the `Language(locale)` form Unity Localization String Table CSV import expects — followed by `Path, Line, Type` helper columns showing where each string was found. Send the CSV for translation, then delete the `Path`, `Line` and `Type` columns and import it back into your Unity Localization String Table.

**I2 Localization format**

Columns: `Key, Type, Desc`, followed by one language column per language — the term table structure of an I2 Localization LanguageSource table. Send the CSV for translation and import it back into your LanguageSource table as-is; there are no helper columns to delete.

Before exporting, the app shows a 50-row preview, and you can switch the preview's source language to inspect the rows column by column.

## The five switches

1. **Lossless mode — off by default.** Turns filtering off and brings back everything the default mode filtered out, including GameObject names and code-like junk strings, so you can check nothing real was filtered away.
2. **Pair already-translated text — on by default.** Recognizes dictionary and switch-statement pairings in your code and places each translation in its correct language column.
3. **Exclude third-party and system folders — on by default.** Excludes the TextMesh Pro, AddressableAssetsData and Plugins folders, Editor folders, Unity Localization system assets and TextMeshPro font assets, so other people's text does not pollute your CSV.
4. **Merge existing localization table — on by default.** Merges your existing Unity Localization String Table CSV or I2 Localization LanguageSource table as described above.
5. **Deep scan external files and custom serialized fields — off by default.** Adds the sixth source: external JSON, TXT, XML and CSV files and your custom serialized fields.

These combine into four working modes: default, lossless, deep scan, and lossless plus deep scan for the most complete audit.

## Free characters and pricing

Scanning and previewing are free and unlimited; characters are charged only when you export the CSV, counting every character written into it, including every language column. If your balance is not enough for a complete export, the whole export is refused and nothing is charged.

- **10,000 free characters** when you register at https://unitytextextractor.tech/ — enough to try the export on your own project.
- **50,000 more free characters** after you complete one full CSV export and send feedback about your experience.
- **100,000 more free characters** when you join the Discord server: https://discord.gg/cEWeasvusB

Paid packs are one-time payments, not subscriptions, and purchased characters never expire:

- **150,000 characters — $3.99**
- **1,500,000 characters — $19.99**

The same packs and charging apply whether you export in Unity Localization format or I2 Localization format. Users in China can pay with Alipay by choosing China as the billing country at checkout.

## Links

- Website: https://unitytextextractor.tech/
- 中文页面: https://unitytextextractor.tech/zh
- Download v1.3.3: https://github.com/xleonmoon-eng/unity-text-extractor/releases/tag/v1.3.3
- itch.io: https://xleonmoon.itch.io/unity-text-extractor
- Discord (joining gives 100,000 free characters): https://discord.gg/cEWeasvusB
- Free MCP preview (returns string/character counts and the first 50 rows; it does not export a CSV): https://github.com/xleonmoon-eng/unity-text-extractor/tree/main/mcp

Made by Leon (Xleonmoon), an independent Unity game developer who manually localized his own game into 12 languages with 1,045 KEY rows, then built this tool so Unity developers no longer have to hunt for player-visible text one string at a time.
