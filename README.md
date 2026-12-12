# SubLingo Translate for Aegisub

An Aegisub automation script that translates dialogue lines with [sublingo.cc](https://sublingo.cc/tools/aegisub-translate-plugin?ref=github) (AI translation), without leaving Aegisub.

- Keeps override tags (`{\an8}`, `{\i1}` …), `\N` line breaks, styles and timing.
- Translate selected lines or every dialogue line.
- Four output modes: replace (keep the original as a comment), replace, or bilingual with the original or the translation on top.
- 30 target languages in the menu.
- Free for 2,000 lines a day, no account. Heavier use takes a sublingo credit pack.

## Install

1. Download [`sublingo-translate.lua`](sublingo-translate.lua).
2. Copy it into Aegisub's `automation/autoload` folder:
   - Windows: `%APPDATA%\Aegisub\automation\autoload\`
   - macOS: `~/Library/Application Support/Aegisub/automation/autoload/`
   - Linux: `~/.aegisub/automation/autoload/`
3. Restart Aegisub, or use **Automation → Rescan Autoload Dir**.

## Use

**Automation → SubLingo: Translate subtitles**, pick the target language, scope and mode, then OK.

The script calls `curl`, which ships with Windows 10+, macOS and most Linux distributions.

## How do I keep the original subtitle above its translation?

Select a dialogue line and choose **Bilingual: original on top**. For example, if the original text is `Bonjour !` and the translator returns `Hello!`, the resulting ASS event looks like this:

```ass
Dialogue: 0,0:00:01.20,0:00:03.50,Default,,0,0,0,,Bonjour !\NHello!
```

Aegisub displays the two strings on separate lines from 1.20 to 3.50 seconds. Both share the original style and time span. Comment lines and ASS vector drawings are skipped. For a subtitle file on a computer without Aegisub, use [SubLingo’s browser guide to translating ASS files](https://sublingo.cc/guides/how-to-translate-ass-subtitles).

## Privacy

The plugin sends the selected dialogue text, including inline override tags, to `https://sublingo.cc/api/translate`. It also sends the target language and any glossary entries you supply. The file name, event timestamps and style definitions stay in Aegisub.

## Status

Version 1.0.0. It has been tested against the live API with a simulated Aegisub environment; please [open an issue](../../issues) if something breaks in your Aegisub build, with your OS and Aegisub version.

Disclosure: this script is made by the people who run sublingo.cc.

## License

MIT
