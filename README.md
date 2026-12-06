# Dream Cartographer

Dream Cartographer is a private-first, single-file dream journal and visual atlas. Record a dream, create a constellation-style map, revisit saved entries, and notice recurring personal imagery without treating symbols as universal meanings.

**[Use it online](https://slmjr.github.io/Dream-Cartographer/)** · **[Download the single HTML file](https://github.com/slmjr/Dream-Cartographer/releases/latest/download/index.html)**

![Dream Cartographer mapping a sample dream as a constellation](docs/screenshot.png)

*Screenshot of the running app with sample content.*


## What it does

- Builds a **Private local map** entirely in the browser, so dream text does not leave the device.
- Keeps a searchable dream journal with waking feelings, vividness, lucid-dream notes, and user-marked details.
- Combines saved maps into a Night Atlas and summarizes recurring items in the Patterns view.
- Optionally creates reflective maps through Venice, the OpenAI API, or another OpenAI-compatible chat-completions endpoint.
- Lets you choose how many earlier dreams are included as context for an external API request: none, 5, 10, 25, or all saved dreams (subject to the app's internal context limit).
- Exports the journal as JSON or Markdown and imports Dream Cartographer JSON backups.

Dream Cartographer is a reflection tool, not a medical, psychological, diagnostic, or predictive service.

## Run it

There is no build step, package manager, installation, account, or server requirement.

1. Download `index.html`.
2. Open it in a modern web browser.
3. Leave **Private local map** selected for fully local mapping, or configure an optional API in **Settings**.

The journal is tied to that browser profile and the page's local storage. Export a JSON backup before clearing browser data, changing browsers, or moving to another device.

## Privacy and API keys

Dreams, drafts, settings, and saved maps are stored in browser storage. They are not automatically synchronized or encrypted. Anyone with access to the same device and browser profile may be able to inspect them.

With **Private local map**, mapping stays on the device. With Venice, OpenAI, or a custom compatible API selected, pressing **Map this dream** sends the current dream and the earlier-dream context selected in Settings directly from the browser to that provider. Review the provider's privacy and retention terms before using it.

API keys are kept in session storage by default. Leaving **Remember this key on this device** unchecked limits persistence to the browser session; exact session behavior depends on the browser. Enabling it stores the key in local browser storage until it is forgotten or browser data is cleared.

Because this is a browser-only application, it cannot keep an API key as securely as a trusted server can. Page scripts, browser extensions, malware, shared browser profiles, or local device access may expose a key. Prefer a restricted, low-limit key where the provider supports one, avoid shared devices, and revoke a key immediately if you suspect exposure.

OpenAI API usage and billing are separate from ChatGPT subscriptions. A ChatGPT subscription does not include OpenAI API credits.

The optional provider integrations were exercised end-to-end against a local mock Chat Completions provider, but release testing did not send requests to live Venice or OpenAI accounts. Provider models, browser cross-origin rules, endpoints, and request formats can change; a provider may reject requests made directly from a local HTML file.

## Backup and restore

Use **Journal → Export JSON** for a restorable backup. **Export Markdown** creates a human-readable copy. Use **Journal → Import** to merge dreams from a JSON export; entries already present are skipped when their stored identity matches.

Keep backups private: they can contain complete dream text and generated reflections.

## Support

Every feature remains free. If you find the project useful, optional donations are welcome through [Ko-fi](https://ko-fi.com/smjp53096). Donations do not unlock features or change the license.

## How it was built

Built by one developer in Japan, working with AI coding assistants (OpenAI Codex and Grok Bot agents). The ideas, scope and review are mine; the assistants wrote most of the code. It is plain HTML, CSS and JavaScript in the browser, with no backend, no account and no analytics, so everything stays on your device unless you choose an AI provider and add your own key.

## License

Dream Cartographer is released under the MIT License. See `LICENSE`.
