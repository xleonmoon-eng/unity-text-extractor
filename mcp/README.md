# Unity Text Extractor MCP (free preview)

Preview-extract all player-visible text from a Unity project for localization.
Scans C# scripts, prefabs, scenes, `.asset` files and existing localization CSV tables.
Returns the total count + first 50 rows (text, path, line, type).

**Full CSV export** (all rows, KEY/Id, language columns), missing-translation audit,
and merging your existing localization table: **https://unitytextextractor.tech/**
Register for 10,000 free characters. Join our Discord for 100,000 more: https://discord.gg/cEWeasvusB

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

## Tool

`extract_unity_text_preview` — input: `projectPath` (Unity project root containing `Assets/`).
Local only: your project never leaves your machine. The desktop tool does not modify your project and contains no AI.
