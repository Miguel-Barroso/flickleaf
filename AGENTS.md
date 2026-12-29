# Flickleaf project conventions

- Apply shared reader changes to the web app, Firefox extension, Chrome extension, and Safari extension together. Keep the tokenizer, playback engine, and reader UI in shared src modules rather than copying fixes between targets.
- For reader changes, build and check all targets. Publish the web update at miguelbarroso.com/flickleaf and provide refreshed Firefox, Chrome, and Safari packages. Keep web About/setup documentation accurate.
- Preserve the quiet reading state across heading cards. Titles must not reveal surrounding controls automatically or move the reading focal point.
- Shell commands use rtk, as instructed by /Users/mb/.codex/RTK.md.

- Keep pace limits and scroll modes directly visible; do not put them behind a settings disclosure.
- **American English (en-US), with the Oxford comma**, in all original English: UI and localization text, docs, comments, new identifiers, commit/PR/issue text, errors and AI prompts. Never rename existing public identifiers, DB columns or serialized fields for spelling. Quotations, proper nouns, third-party names, non-English text and versioned consent/legal wording stay as they are (changing the latter follows the consent process). Language only: units, currency and date formats follow the market.
