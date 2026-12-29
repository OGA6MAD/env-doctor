# EnvDoctor 🩺

A zero-dependency, **100% client-side** `.env` auditor and `.env.example` generator. Keep your API keys and secrets safe — everything runs locally in your browser with zero network requests.

## ✨ Why EnvDoctor?
Developers often hesitate to paste `.env` files into online tools due to privacy risks. **EnvDoctor** solves this by running entirely in your browser: no backend, no analytics, and no data ever leaves your device.

## 🚀 Features
- **Secret Leak Scanner:** Automatically flags potential OpenAI/Anthropic-style keys, GitHub tokens, AWS access keys, JWTs, and private key blocks.
- **Syntax & Duplicate Checks:** Catches missing `=` separators, whitespace inside variable names, trailing spaces in values, and duplicate keys.
- **`.env` vs `.env.example` Diff:** Compares both files to highlight missing required variables and undocumented extras.
- **One-Click Sanitizer:** Generates a clean, ready-to-share `.env.example` with all secret values stripped.

## 🛠️ Usage
1. Open the live site (or simply open `index.html` in any modern browser).
2. Paste your `.env` content into the left panel.
3. *(Optional)* Paste your `.env.example` into the right panel to compare.
4. Click **Run Full Audit** or **Generate .env.example**.

## 🔒 Privacy Guarantee
Zero tracking. Zero cookies. Zero server calls. Everything executes purely with vanilla HTML, CSS, and JavaScript.

## 📄 License
MIT
