# Islamify.ai Plugin for Google Antigravity

The official **Islamify.ai** plugin for **Google Antigravity**, maintained by non-profit **EMAD gUG (haftungsbeschränkt)** in Munich, Germany.

Connect Antigravity directly to our remote MCP server (`https://mcp.islamify.ai/mcp`) via OAuth 2.1 + PKCE to access unaltered Arabic Qur'an verses in 10 languages, exact 604-page Medina Mushaf splits, deterministic Hifz (Mutashabihat) twin-verse comparisons, 10 classical Hadith collections, quote verification, and over 5,100 classical and written-licensed Islamic scholarly works. With the optional `keys:manage` scope, it can also manage and permanently revoke your Islamify.ai REST API keys (with two-step confirmation) and set spending caps.

## Installation

Install directly from GitHub via the Antigravity CLI:

```bash
agy plugin install https://github.com/Islamify-ai/islamify-antigravity-plugin
```

On first tool call, sign in seamlessly via OAuth 2.1 in your browser. No local secrets or environment variables are required.

## Included Capabilities (13 MCP Tools)

- **Qur'an & Medina Mushaf:** `islamify_quran_lookup` (10 languages: `de`, `en`, `ar`, `tr`, `bs`, `id`, `ur`, `bn`, `fa`, `fr`) and `islamify_quran_mushaf` (604 Medina Mushaf pages with optional 2–8 part splits).
- **Hifz Memorization:** `islamify_hifz_helper` for twin-verse / Mutashabihat comparisons and structured recall notes.
- **Classical Hadith & Quote Checks:** `islamify_hadith_search` across 10 classical collections, `islamify_verify_quotes`, and read-only `search` / `fetch`.
- **Classical Scholarly Works:** `islamify_scholarly_sources`, `islamify_translate_source`, and `islamify_ask_verified` (educational reference only, not a personal fatwa).
- **Account & Key Management:** `islamify_account_status`, `islamify_manage_api_key`, and `islamify_revoke_api_key`.

## Privacy & Data Handling

Operated by **EMAD gUG** on servers in **Germany**. Prompt texts and generated answers are **not** stored in usage telemetry logs, and AI-assisted inference runs strictly with **zero AI model training**. OAuth access tokens expire after 30 days, refresh tokens after up to 365 days of inactivity (or immediately upon disconnect), technical call counts are purged after 90 days, and statutory billing records are kept for 8 years under German law.

## Documentation & Contact

- Setup & Docs: https://platform.islamify.ai/mcp-setup?lang=en
- Privacy Policy: https://platform.islamify.ai/privacy?lang=en
- Terms of Use: https://platform.islamify.ai/terms?lang=en
- Sources & License Register: https://platform.islamify.ai/sources?lang=en
- Support: help@islamify.ai · Privacy: datenschutz@islamify.ai
