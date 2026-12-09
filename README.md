🚀 **We're live on Product Hunt today** — [Support us on Product Hunt](https://www.producthunt.com/products/unity-text-extractor)

# Unity Text Extractor

Extract every string from a Unity project — hardcoded in scripts, serialized in prefabs, scenes and assets — into one translation-ready CSV.

A small Windows tool that scans a Unity project folder outside the Editor, parses C# with Roslyn (a real syntax tree, not regex), reads the serialized text fields inside prefabs, scenes and assets, and exports a single CSV you can hand to a translator.

## Watch the demo

[![Unity Text Extractor demo](https://img.youtube.com/vi/LI8JDFXEeyk/hqdefault.jpg)](https://www.youtube.com/watch?v=LI8JDFXEeyk)

A 2-minute demo: extracting hard-coded strings from C# code, prefabs, scenes and `.asset` files into one translation-ready CSV.

## What it extracts

- Every C# string literal, normal and interpolated. Placeholders stay intact: `$"{name} earned {coins} coins!"` becomes `"{name} earned {coins} coins!"`
- Text fields inside prefabs, scenes and assets: `m_Text`, `m_text`, `m_Caption`, `m_Title`, `m_Description`, `m_Name`, `m_Label`, `m_Content`
- Escaped text restored: `\u4F60\u597D` becomes `你好`, `\n` becomes a real newline
- Duplicate strings grouped, with every file and line they appear on
- Lossless mode: collect everything and filter manually

## What it skips

`Debug.Log` / `LogWarning` / `LogError`, `print`, `PlayerPrefs.*`, `Resources.Load`, `GameObject.Find`, `FindObjectOfType(s)`, comments and attributes.

## Output

One CSV with the columns `Key, Id, Text, Path, Line, Type`. Imports into I2 Localization, or opens in Excel / Google Sheets.

## Download

- [**GitHub Releases**](https://github.com/xleonmoon-eng/unity-text-extractor/releases/latest)
- [**itch.io**](https://xleonmoon.itch.io/unity-text-extractor)
- [**Medium**](https://medium.com/@xleonmoon/unity-localization-pulling-every-string-out-of-scripts-prefabs-scenes-and-assets-into-one-2213eaa45464)
- [**Website**](https://unitytextextractor.tech)

## Requirements

Windows 10/11 (64-bit). No Unity Editor, no plugins, no changes to your project. Nothing is uploaded — the tool only reads the folder, so it works with any Unity version.

## Free to try

10,000 characters on sign-up.
