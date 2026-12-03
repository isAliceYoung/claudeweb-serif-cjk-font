# Serif CJK Font Pack for ClaudeWeb

A zero-code declarative font plugin (`fonts-v1`) for ClaudeWeb packaging the web-optimized `.woff2` builds from [Moirania/Anthropic-Serif-CJK-Extension](https://github.com/Moirania/Anthropic-Serif-CJK-Extension).

## Included Fonts

| Dropdown Label | File | Size | Coverage |
| --- | --- | --- | --- |
| **Serif CJK (Full)** | `fonts/AnthropicSerifWebText-Full.woff2` | ~8.4 MB | Latin + CJK Unified Ideographs (SC/TC, Medium CJK) + Kana + Hangul + Greek/Cyrillic + Symbols |
| **Serif CJK (Bold CJK)** | `fonts/AnthropicSerifWebText-CJK-Only-Bold.woff2` | ~7.2 MB | Latin + CJK Unified Ideographs with heavier Chinese stroke weight (Bold CJK) |

Both variants appear independently in **Settings → Appearance → Fonts** (**Interface font** and **Response font**) and are fetched lazily on demand only when selected, then cached per plugin version in the browser.

## Installation in ClaudeWeb

1. Ensure your ClaudeWeb host supports Plugin API v2 with the `fonts-v1` capability.
2. Open **Settings → Plugins**, click **Add** → **Plugin**, and enter this repository URL:
   ```text
   https://github.com/isAliceYoung/claudeweb-serif-cjk-font
   ```
3. Click **Install** and enable the plugin.
4. Open **Settings → Appearance → Fonts** and select **Serif CJK (Full)** or **Serif CJK (Bold CJK)** under **Plugin fonts**.

## Credits & Licensing

Font files are sourced directly from [Moirania/Anthropic-Serif-CJK-Extension](https://github.com/Moirania/Anthropic-Serif-CJK-Extension). Please refer to [LICENSE](LICENSE) and [OFL.txt](OFL.txt) for upstream license terms (the added CJK/multilingual outlines are licensed under SIL Open Font License 1.1; the upstream Latin outlines retain their original proprietary terms).
