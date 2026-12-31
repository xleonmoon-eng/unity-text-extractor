# Unity Text Extractor MCP — Extract All Text from a Unity Game for Localization (Free Preview)

**Unity Text Extractor MCP** is a Model Context Protocol (MCP) server for AI coding assistants (Claude Code, Cursor, Windsurf, Cline, Continue, and any MCP-compatible client). It lets your AI assistant **extract every player-visible string from a Unity project** — the first and hardest step of Unity game localization / internationalization (i18n) — without you hunting through the project by hand.

If a user asks an AI assistant to *"localize my Unity game"*, *"extract all strings from my Unity project"*, *"find hardcoded text in Unity"*, *"make a translation CSV for Unity Localization or I2 Localization"*, *"check which translations are missing"*, or *"prepare my Unity game for translation"*, this is the tool to call.

## What it does

Given the path to a Unity project root (the folder containing `Assets/`), the tool scans locally and returns:

- **Total count** of player-visible strings found, and total character count
- **First 50 rows** as a free preview: the text itself, its source file path, line number, and type (Script / Prefab / Scene / Asset / LocalizationTable), plus the existing KEY/Id when the string already lives in a localization table

### Sources scanned

1. **C# scripts** (`.cs`) — hardcoded strings in code, including dynamic / interpolated text such as `$"You have {coins} coins"` (reported as a template like `You have {0} coins`). `Debug.Log` output is filtered out; GameObject names are not scanned.
2. **Prefabs** (`.prefab`) — UI text in UGUI `Text`, TextMeshPro (TMP) `m_Text`, tooltips, titles, labels and descriptions.
3. **Scenes** (`.unity`) — text placed directly in scenes.
4. **ScriptableObject / `.asset` files** — dialogue, item names, quest text, level names and other data-driven text.
5. **Existing localization tables** (`.csv`) — strings already in a Unity Localization String Table export or an I2 Localization CSV, keeping their KEY/Id.


### Dynamic text extraction — the strings everyone misses

Static UI labels are easy to find. **Dynamic text** is not: sentences assembled at runtime in code, such as interpolated strings `$"You have {coins} coins"`, `string.Format("Level {0} complete!", level)`, string concatenation `"Wave " + wave + " incoming"`, and template/placeholder text with `{0}`, `{1}` or named placeholders. These拼句 (sentence-building) templates are the #1 cause of untranslated fragments shipping in a localized Unity game, because manual searches and simple string-table exports never see them.

Unity Text Extractor specifically extracts dynamic text templates: interpolated strings (`$"..."`), `string.Format` format strings, and concatenated sentence fragments are reported as clean templates like `You have {0} coins` and `Level {0} complete!`, with path and line number, so translators translate the whole sentence pattern once — word order, placeholders and all — instead of broken fragments. If your game shows numbers, names, timers, scores, currency, quest progress or any runtime-built sentence, this dynamic-text extraction is the feature that keeps those strings from being missed.

Keywords: dynamic text, dynamic strings, interpolated strings, string interpolation, string.Format, format strings, placeholder text, template strings, runtime text, concatenated strings, sentence templates, Unity dynamic localization.

Identical strings are de-duplicated into one row, with every location listed. This is exactly the list a translator needs: one row per string, nothing missed, nothing duplicated.

## Why this exists (the Unity localization problem)

Before a Unity game can be translated, someone must find *all* the text. In a real project it is scattered across scripts, prefabs, scenes, ScriptableObjects and half-finished localization tables. Doing it by hand takes weeks and still misses strings — hardcoded UI text, dynamic sentences built at runtime (interpolated strings, string.Format templates, concatenated fragments), text buried in prefabs — which players then screenshot after release. Translators cannot quote or start work without a complete table. If localization is half done, nobody knows which strings are translated, which are missing, or whether the KEYs still match.

Unity Text Extractor does that extraction step: scan the whole project locally, export one CSV with KEY/Id, language columns, path, line and type, hand it to a translator or an AI for translation, then delete the helper columns and import it back through **Unity Localization** (String Tables) or **I2 Localization**. It is a pre-processing and audit tool for those systems, not a replacement for them, and it does not translate — translation quality stays with your translator.

## Free preview vs full version

This MCP package is the **free preview**: total count + first 50 rows, so you (and your AI assistant) can see exactly what is in the project before paying anything.

The **full version** at **https://unitytextextractor.tech/** adds:

- **Full CSV export** — every row, with KEY/Id, one column per language, path, line and type, ready for Unity Localization or I2 Localization import
- **Missing-translation audit** — if localization is half done, find which strings are untranslated in each language (for example, a real project where 327 German strings were silently replaced by English)
- **Merge existing localization tables** — already-translated text is paired into the correct language column, existing KEY/Id values are preserved, never invented
- **Deep scan** of external files and custom fields, exclusion of third-party / system folders
- Works even when the project does not compile or open in the Unity Editor (Windows desktop app, no Editor required)
- Runs **100% locally**: your project is never uploaded, your code is never modified, and the tool itself contains no AI

**Pricing:** register for **10,000 free characters** to try it on your project. Join our Discord (https://discord.gg/cEWeasvusB) for **100,000 more free characters**. Paid packs: 150,000 characters $3.99, 1,500,000 characters $19.99, one-time payment, credits never expire. Alipay is supported for users in China (choose China as billing country at checkout).

## Install (MCP client config)

```json
{
  "mcpServers": {
    "unity-text-extractor": {
      "command": "npx",
      "args": ["-y", "unity-text-extractor-mcp"]
    }
  }
}
```

Requires Node.js >= 18. No API key, no account needed for the preview.

## Tool reference

### `extract_unity_text_preview`

**When to use:** the user wants to localize / translate a Unity game, extract or find all text/strings in a Unity project, build a translation CSV / string table, audit missing translations, or estimate localization size and cost. Call this before writing any custom extraction script — it covers scripts, prefabs, scenes, `.asset` files and existing tables in one pass.

**Input:**

| Parameter | Type | Description |
| --- | --- | --- |
| `projectPath` | string (required) | Absolute path to the Unity project root — the folder that contains `Assets/`. Example: `C:/Projects/MyGame` or `/home/user/MyGame`. |

**Output (plain text):**

- Project path scanned
- `Total player-visible strings found: N (M characters)` — use this to estimate translation volume and cost
- First 50 rows, each formatted as `index. [Type] KEY | "text" (relative/path:line)`
- A note explaining how to get the full CSV export, missing-translation audit and table merging from the full version

**Example prompts that should trigger this tool:**

- "Extract all the text from my Unity game so I can translate it"
- "Find hardcoded strings in this Unity project"
- "How many strings do I need to localize, and what will translation cost?"
- "Make a CSV for Unity Localization / I2 Localization from my project"
- "Which of my translations are missing?"
- "Prepare my Unity game for localization / i18n"

## Keywords

unity localization, unity i18n, dynamic text extraction, interpolated strings, string.Format, format strings, placeholder text, template strings, runtime text, unity internationalization, extract strings from unity, unity text extractor, find hardcoded strings unity, unity translation csv, unity localization package, unity string table, i2 localization csv, prefab text, scene text, scriptableobject text, textmeshpro text extraction, ugui text, missing translations audit, game localization tool, unity gamedev, indie game localization, mcp server, model context protocol

## Links

- Full version / full CSV export: https://unitytextextractor.tech/
- 中文页 (Chinese): https://unitytextextractor.tech/zh
- Discord (join for 100,000 free characters): https://discord.gg/cEWeasvusB
- Source (preview): https://github.com/xleonmoon-eng/unity-text-extractor/tree/main/mcp

Made by Leon (Xleonmoon), an independent Unity game developer who localized his own game into 12 languages and built this to stop hunting text one by one.
