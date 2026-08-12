# Security Policy

## Reporting a vulnerability

Please use GitHub's private vulnerability-reporting feature for this repository if it is available. Do not post API keys, complete dream entries, exported journals, or other sensitive data in a public issue.

If private reporting is unavailable, open a minimal public issue asking for a private contact channel. Include only a general description until a private channel is established.

Useful reports include the affected browser and version, clear reproduction steps, expected and observed behavior, and a minimal sanitized example. Please allow reasonable time for investigation before public disclosure.

## Browser-only security model

Dream Cartographer is a standalone HTML application with no trusted backend. Journal data and settings are stored in the browser. API keys are kept in session storage by default; selecting **Remember this key on this device** moves the selected key to persistent local browser storage.

Browser-side keys are exposed to the security boundary of the page, browser profile, installed extensions, and device. Users should:

- use restricted, low-limit API keys where supported;
- leave key remembering disabled on shared or untrusted devices;
- review custom endpoints before sending dream content;
- export and protect journal backups as sensitive personal data;
- use **Forget API keys** and revoke provider keys after suspected exposure; and
- keep the browser and operating system up to date.

OpenAI API billing is separate from ChatGPT subscriptions. Unexpected use should be investigated through the relevant API provider, and an exposed key should be revoked promptly.
