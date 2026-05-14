# Privacy Policy — AI Right-Click

**Last updated: May 2026**

> **Summary:** AI Right-Click processes all text entirely on your device using Chrome's built-in AI (Gemini Nano). No selected text, no AI responses, and no browsing data is ever sent to any server.

---

## 1. What This Extension Does

AI Right-Click adds AI-powered actions (summarize, translate, rewrite, fix grammar, explain, and chat) to your browser's right-click context menu. When you select text and trigger an action, it is processed by Chrome's built-in on-device AI model and the result is shown directly in your browser.

## 2. Data We Collect

We collect **no personal data**. Specifically:

- **Selected text** — passed directly to the on-device AI and immediately discarded. Never stored, logged, or transmitted.
- **AI responses** — displayed on screen only. Never stored, logged, or transmitted.
- **Browsing activity** — not accessed. The extension does not read URLs, page content, history, or cookies.

## 3. Data Stored Locally

The extension stores the following in your browser's local storage (`chrome.storage.local`):

- Your menu item toggle preferences (which of the 8 actions are enabled)
- Your target translation language and default rewrite tone
- Aggregate usage counts per action (e.g., "Summarize used 12 times") — no content is stored, only counts

This data never leaves your device and is not accessible to us or any third party.

## 4. Data Transmitted

**None.** The extension makes zero network requests. There are no external APIs, no analytics, no telemetry, and no third-party SDKs. All AI inference runs on-device via Chrome's built-in Gemini Nano model, managed entirely by Google Chrome.

## 5. Third-Party Services

This extension uses Chrome's built-in AI APIs (Gemini Nano), which are part of Chrome itself. How Google handles the on-device model is governed by [Google's Privacy Policy](https://policies.google.com/privacy). The extension developer has no access to data processed by these APIs.

## 6. Permissions Justification

| Permission | Reason |
|---|---|
| `contextMenus` | Add actions to the right-click menu |
| `activeTab` | Display the result panel on the current page |
| `scripting` | Inject the result panel UI into the page |
| `storage` | Save your preferences and usage counts locally |

The content script runs on all pages (`<all_urls>`) because right-click AI actions must be available on any webpage. No page content other than the user's explicitly selected text is ever read or processed.

## 7. Children's Privacy

This extension is not directed at children under 13 and does not knowingly collect any information from children.

## 8. Changes to This Policy

If this policy changes materially, the "Last updated" date above will be updated.

## 9. Contact

Questions? Open an issue on [GitHub](https://github.com/kodeofkartik/ai-right-click).
