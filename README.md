# styleswitch

A single-file Python code generator web app for GitHub Pages that turns your personal coding quirks into toggles, compiles them into a prompt, and generates Python snippets via Pollinations.

## Features

- **18 Python style switches** organized across four categories (formatting, types/syntax, docs/comments, and structure/idioms).
- **Presets & temperature control** for quick switching between styles.
- **Prompt Inspector & Dry Run mode** so you can inspect or copy the generated prompt without calling an API.
- **Shareable state** via JSON import/export and `#style=...` URL hashes.
- **Export** generated code directly as a `.py` file.

## Quick Start (GitHub Pages)

1. Make sure your repository is **Public** (standard GitHub Pages hosting requires a public repo).
2. Add `index.html` to the repository root (or `/docs`).
3. Go to **Settings > Pages**.
4. Under **Build and deployment > Source**, choose **Deploy from a branch**, select **main** and **/ (root)**, and save.
5. Open `https://<username>.github.io/<repo>/` after a minute or two.

## Pollinations API Key & Privacy

- Enter your Pollinations API key in the UI only when you want live generation.
- Do **not** hardcode API keys into `index.html` or commit secrets/keys to the repository.
- Because this runs client-side in the browser, requests go directly from your session to the configured endpoint; use **Dry Run / Copy Prompt** if you prefer not to send a key from the page.

## Limitations

- LLMs do not always obey negative or contradictory style constraints (for example, conflicting formatting/verbosity toggles), so treat the output as a starting draft and run your own linter/formatter.
- Third-party API endpoints and auth headers can change over time.
