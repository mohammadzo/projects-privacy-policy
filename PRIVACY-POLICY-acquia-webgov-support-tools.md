# Privacy Policy — Acquia Web Governance Support Tools

**Last updated: 2026-07-31**

## Who this extension is for

Acquia Web Governance Support Tools is an internal Chrome extension restricted to Acquia Inc. employees. It is not available to the general public.

## Data collected and how it is used

| Data | Purpose | Stored | Shared |
|------|---------|--------|--------|
| Active page URL, title, meta tags, and head HTML snippet | Sent as context with AI assistant queries so the assistant can answer page-specific questions | Not retained after the request completes | Sent only to Acquia's internal LiteLLM AI gateway (`gateway-internal.ai.acquia.io`) |
| AI API key | Authenticates requests to Acquia's internal AI gateway | Stored locally in `chrome.storage.local` on the user's machine only | Never transmitted outside the user's machine except as a Bearer token to the internal gateway |
| Web Governance domain configuration | Temporarily held in `chrome.storage.local` to support copy/paste between browser tabs during a support session | Cleared when the user clicks Clear or closes the browser | Never transmitted anywhere |
| Form autofill rules | Saved by the user to automate internal support workflows | Stored in `chrome.storage.local` and optionally in `chrome.storage.sync` (scoped to the signed-in Chrome profile) | Never transmitted anywhere |

## Data NOT collected

This extension does not collect, store, or transmit:

- Browsing history
- Passwords or form field contents (autofill rules store only user-defined selectors and values, never captured keystrokes)
- Personal identifiable information
- Analytics or usage telemetry
- Any data to third-party services

## AI assistant

When the AI tab is used, the active page's URL, title, meta tags, and a snippet of the page `<head>` are sent alongside the user's prompt to **Acquia's internal LiteLLM AI gateway** (`https://gateway-internal.ai.acquia.io`). This gateway is operated by Acquia and subject to Acquia's internal data handling policies. No data is sent to any external AI provider directly from this extension.

## Permissions justification

| Permission | Reason |
|-----------|--------|
| `activeTab` | Required to read the URL and run diagnostic scripts on the page the engineer is currently troubleshooting |
| `tabs` | Required to identify the active tab for context capture and script injection |
| `scripting` | Required to inject on-page diagnostic and autofill scripts |
| `storage` | Required to save AI settings, autofill rules, and domain configuration locally |
| `webRequest` / `webRequestAuthProvider` | Required to intercept HTTP Basic Auth challenges and supply saved credentials for autofill rules |
| `<all_urls>` host permission | Support engineers work on any customer domain; the specific URL cannot be known in advance |

## Data retention

All data stored by this extension lives in the user's local Chrome profile (`chrome.storage.local`). It is never sent to any Acquia server except as described above. Users can clear all stored data at any time via the Settings tab → Clear, or by removing the extension.

## Contact

For questions about this privacy policy, contact the Acquia Web Governance engineering team.
