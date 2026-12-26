# Development Log

## 2026-12-26

- Renamed the "Message Board" section to "Other" in `data/sections/message.json` (title only).
- Added a "Dev Log" button to the "Other" section, linking to `https://fengpwner.github.io/FengPwner/devlog`.
- Documented which files need to change when renaming or restructuring a section (`message.json`, `sections.json`, `style.css`).
- Added `FengTeam` (峰普尔开发团队) as a second organization inside the existing Organization module by converting `org` to an array and updating `renderSections` in `index.html`.
- Clarified that adding a new extension only requires editing `data/extensions.json`.

## 2026-12-25

- Added responsive multi-column layout for wide screens: `@media (min-width:720px)` for two columns and `@media (min-width:1100px)` for three columns on the Tools section.
- Updated `index.html` `renderSections` to output `data-section-id` on each `.section` so CSS can target individual modules.
- Updated `assets/style.css` to make `.container` scroll internally on desktop and revert to full-page scroll on mobile.
- Added a "Message Board" section (`data/sections/message.json`) linking to `https://fengpwner.github.io/Message/`, placed after Tools and before Contact.
- Added the "Shell Panel" extension to `data/extensions.json`.
- Split sections into individual JSON files under `data/sections/` with `data/sections.json` acting as an index, so new modules can be added by dropping a file and appending its name to the index.
- Refactored the site to a single `index.html` driven by JSON (`languages.json`, `ui.json`, `sections/*.json`, `extensions.json`); removed the 15 per-language HTML pages and the URL-parameter language switch.
- Language switching now happens in-page via a `<select>` in the top-right corner, stored in `localStorage`, with default language `en`.

## 2026-12-24

- Added 12 more languages (Hindi, Spanish, Arabic, French, Bengali, Portuguese, Indonesian, Urdu, Russian, German, Korean, Vietnamese) alongside English, Chinese, and Japanese.
- Updated `data/extensions.json` with localized names for every language (`name_zh`, `name_ja`, `name_hi`, …).
- Fixed translation errors: "File Corruption" → "文件损坏器", "Text Converter" → "文本加密转换器".
- Removed the top-right `user@fengpwner: ~/profile` pseudo-element from `assets/style.css`.
- Extracted shared CSS into `assets/style.css` and linked it from each language page.
- Replaced the flat language link list with a compact `<select>` dropdown to prevent crowding when many languages are added.
- Added a Japanese version (`index-ja.html`) with full translations.
- Switched language switching to dynamic rendering from `data/languages.json` so adding a language no longer requires editing every HTML file.
- Added a Tools module between Extensions and Contact, and moved all tool pages (`attack.html`, `FengACS.html`, `FengPC.html`, `MPPT.html`, `damage.html`, `dB.html`, `decode.html`, `fullscreen.html`, `network.html`) under `tools/`.
- Added a "Tools Source Code" link to the Tools module pointing to `https://github.com/FengPwner/FengPwner/tree/main/tools`.
- Extracted module rendering into `data/sections.json` and per-section JSON files to avoid editing every HTML file when adding a module.
- Reverted the multi-language feature temporarily after async `fetch` caused language switching to fail, then reintroduced it as separate per-language HTML files.

## 2026-12-23

- Initial multi-language exploration: proposed external JSON language packs loaded at runtime via `data-i18n` attributes.
- Implemented a language selector in the top-right corner of the container.
- Fixed language switching not taking effect immediately: switched from async `fetch` to inline language packs, then back to external JSON with `cache: 'no-store'`, request disabling, and fallback to `en`.
- Decided to remove the multi-language feature entirely and revert to the original single-page English version.
- Proposed splitting into separate English and Chinese HTML files with a shared `extensions.json` for live-updating extension entries.
- Implemented `index.html` + `index-zh.html` with a top-right language switch link and shared `data/extensions.json`.

## 2026-12-22

- Added `data-i18n` markers to translatable nodes in `index.html`.
- Created `langs/en.json` and `langs/zh-CN.json` language packs.
- Added a runtime loader script that detects language from URL parameter, `localStorage`, or `navigator.language`.
- Added a language dropdown to the top-right corner of the container.
- Explained how to extend to additional languages by copying HTML, adding fields to `extensions.json`, and updating the language switch.