# DevLog Redactor privacy policy

DevLog Redactor processes pasted logs, explicitly selected page text and files on your device. Redaction and license verification run offline. The developer collects no browsing history, log content, identifiers, analytics or crash reports through the extension.

The popup requests temporary access to the active tab and scripting only to read selected text when you click **Use tab selection**. It has no host permissions or background content scripts. Clipboard writes occur on your action. Source logs and previews live in page or worker memory until you close the view. Downloaded logs, audits and the system clipboard remain under your control.

The extension uses local browser storage for redaction preferences, custom rules, prompt templates and the signed license. Browser sync is unused. Uninstall the extension to clear its local storage. Previously exported files and clipboard contents are managed separately by your operating system.

Selecting **Get Pro License ($29 one-time)** opens the seller's product page in a separate tab. The browser requests that page only when you follow the link. The link carries no log text, filenames, settings or license data. Payment and fulfillment take place outside the extension. The signed key contains a random license ID, tier, payment channel and issuance time, plus an optional expiry. Activation checks its signature locally.
