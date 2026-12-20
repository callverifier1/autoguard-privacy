# Privacy Policy — AutoGuard: PII Shield for AI Assistants

**Effective Date:** December 19, 2026  
**Last Updated:** December 19, 2026

## Summary

**AutoGuard does not collect, transmit, sell, or share any personal data or browsing data.** All detection, masking, and restoration happen 100% locally inside your browser.

---

## 1. Data Collection

AutoGuard collects **no data of any kind**. Specifically, AutoGuard does not:
- Send prompt text, detected entities, or AI responses to any server
- Use analytics, telemetry, crash reporting, ads, or tracking scripts
- Create user accounts or collect names, emails, or identifiers
- Sell, rent, or transfer user data to third parties

---

## 2. How Data Is Processed Locally

AutoGuard operates exclusively on supported AI assistant websites (`chatgpt.com`, `chat.openai.com`, and `claude.ai`):
- **Prompt Inspection & Masking:** When you attempt to send a prompt, AutoGuard scans the text locally in memory using built-in regex/checksum detectors and any custom rules you define.
- **Unmasked Viewer:** When you click "See Unmasked Values" under an assistant reply, AutoGuard opens a local `chrome-extension://` page and passes the masked text and session token map locally (via `sessionStorage`, cleared immediately upon read, or local `postMessage` from the opener tab) to restore values on your screen.

---

## 3. Local Storage

AutoGuard stores only the following data on your device. None of it leaves your browser or is synced externally:

| Data | Storage Location | Purpose |
|------|------------------|---------|
| Extension settings (enabled entity types, placeholder format, allow-list, custom regex rules, per-site toggles, auto-send settings) | `chrome.storage.local` | Remember your preferences locally |
| Audit log (timestamp, site hostname, entity type, placeholder token such as `[EMAIL_1]`, character length) | `chrome.storage.local` | Provide a local record of masking events (**original sensitive values are never stored**) |
| Per-tab session token maps & masked counts (managed by the service worker) | `chrome.storage.session` / page memory | Map placeholders consistently during a tab session; cleared when the tab or browser closes |

You can view, export, or delete your audit log and settings at any time from the AutoGuard **Options** page, or by uninstalling the extension.

---

## 4. Network Access & Security

AutoGuard enforces the following Content Security Policy in `manifest.json`:

```text
default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'none';
```

The `connect-src 'none'` directive is enforced by Chrome at the browser platform level, preventing the extension from making network requests.

---

## 5. Permissions Used

- **`storage`:** Saves settings and the metadata-only audit log locally on your device.
- **`activeTab`:** Reads the active tab's hostname when you open the popup to display accurate per-site protection status.
- **Host permissions (`chatgpt.com`, `chat.openai.com`, `claude.ai`):** Injects AutoGuard's content script only on these supported sites to intercept sends, display the local Preview Modal, apply masks, and show the "See Unmasked Values" button.

---

## 6. Third-Party Services

AutoGuard does not integrate with any third-party analytics, advertising, cloud storage, or API services. Prompts you choose to submit (masked or unmasked) are sent directly by your browser to the AI service you are visiting (ChatGPT or Claude) under that service's own privacy policy.

---

## 7. Children's Privacy

Because AutoGuard does not collect any personal information from any user, it does not knowingly collect personal information from children under 13.

---

## 8. Changes to This Policy

If AutoGuard's data handling practices ever change, this policy will be updated with a revised "Last Updated" date before any updated version is released.

---

## 9. Contact

If you have questions about this privacy policy or AutoGuard's privacy architecture, please contact:

- **Email:** `callverifier1@gmail.com`
- **Repository:** https://github.com/callverifier1/autoguard-privacy
