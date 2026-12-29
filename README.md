# SmartComplete

A Chrome extension that provides context-aware AI writing suggestions directly in web text fields.

## How it works

- A Manifest V3 content script detects supported text inputs and observes typing.
- Debounced requests send the current text and active tab's title and URL to the extension's background service worker.
- The service worker requests a completion from OpenRouter (originally using a Mistral 24B-based model).
- Suggestions appear as inline ghost text and can be accepted with Tab.

```mermaid
flowchart LR
    A[Text input] --> B[Content script]
    B -->|Debounced message| C[Background service worker]
    C -->|Completion request| D[OpenRouter]
    D --> C
    C --> B
    B --> E[Inline suggestion]
```

**Stack:** JavaScript, Chrome Extensions API (Manifest V3), DOM APIs, OpenRouter.

## Run locally

1. Clone this repository and open Chrome's extensions page (`chrome://extensions`).
2. Enable Developer mode, select **Load unpacked**, and choose the repository directory.
3. Configure your own OpenRouter API key in the extension's local storage. The prototype has no key-entry interface yet; use the extension's service worker inspector to set the `OPENROUTER_API_KEY` storage entry using the Chrome storage API.
4. Refresh a non-sensitive test page, type in a supported input, pause briefly, and press Tab to accept the suggested text.

The original free model may no longer be available; select a compatible model in `background.js` if necessary. Never commit API credentials.

## Repository structure

| File | Responsibility |
| --- | --- |
| `manifest.json` | Extension configuration and permissions |
| `contentScript.js` | Input handling, debounce, ghost text, and suggestion acceptance |
| `background.js` | Tab metadata, message handling, and model API requests |
| `popup.html` / `popup.js` | Extension status popup |

## Limitations and privacy

Experimental prototype, not a published or production-ready Chrome extension. It requests broad website permissions and sends typed text, the page title, and URL to an external AI provider. Use it on non-sensitive test pages only, never for passwords, financial data, or private messages. Debug logging and broad access should be addressed before wider distribution.
