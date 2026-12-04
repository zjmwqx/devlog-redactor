# DevLog Redactor

Redact a stack trace, console log or environment file on your device, then copy a Markdown debugging prompt. Repeated matches share a numbered placeholder within an operation. A batch shares one numbering scheme across all its files.

## Install and use

**VS Code** — In Extensions, choose **Install from VSIX** and select the release VSIX. Select log text, open its context menu and choose **DevLog Redactor: Redact Selection & Copy AI Prompt**. Use **Redact Active File into Preview** in the Command Palette to inspect a separate unsaved document.

**Chrome** — For local installation, extract the release ZIP. In `chrome://extensions`, enable Developer mode and choose **Load unpacked**, selecting the directory containing `manifest.json`. Open the toolbar popup, paste text and choose **Redact & copy prompt**. **Use tab selection** imports and redacts a selection from the active page. **Open workspace** opens a larger local view for longer logs and batch exports.

Free includes every built-in detector, local preview and the debugging prompt. Private RFC 1918 addresses are included by default. Enable public IPv4 addresses and UUIDs in redaction settings. Review the preview before sharing. Pattern matching can miss unfamiliar formats and free-form identifying information.

A **$29 one-time Pro license** adds custom regex rules, editable prompts, GitHub Issue, Incident Postmortem and Cursor Bug Report templates, plus counts-only audit JSON and batch ZIP export. Activate the signed key in **Pro tools** in Chrome or **Activate Pro License Key** in VS Code. Each extension stores its own activation.

Custom rules are a JSON array. Each pattern masks its full match. This rule masks internal ticket numbers.

```json
[{"label":"TICKET","pattern":"BUG-[0-9]+","ignoreCase":true}]
```

Batch exports use numbered filenames in sorted source-path order. The mapping and source paths stay out of the ZIP. Select up to 200 UTF-8 text files, 2 MiB each and 16 MiB total. Binary or malformed UTF-8 input aborts the export. Both clients terminate a stalled redaction worker after 12 seconds.

## Build on Windows

Use Node.js 22.15 or later. `npm.cmd` invokes npm directly from PowerShell when script execution is restricted. Dependency installation needs the npm registry or a populated cache. The installed extensions run entirely offline.

```powershell
npm.cmd install
npm.cmd run build
npm.cmd test
npm.cmd run package
Get-FileHash dist/*.zip,dist/*.vsix -Algorithm SHA256
```

For a locked clean install use `npm.cmd ci`. Release bundles and `SHA256SUMS.txt` are in `dist/`. The TypeScript core compiles to `packages/core/out/`. The browser and editor adapters bundle their local workers with esbuild. Packaging uses an explicit archive inventory and the official VS Code packaging tool.

## Operator fulfillment

1. Offer a $29 one-time product through your Paddle merchant account. For USDC, publish your receiving address, accepted network, token contract and amount in the seller's payment instructions. Checkout and fulfillment happen outside the extensions.
2. Confirm a completed Paddle order in your merchant dashboard, or confirm receipt of 29 USDC on the advertised network at the correct address and contract. Reconcile each payment reference in your private order records before issuing the key.
3. Issue one signed license using the matching channel. Deliver the output to the buyer privately. The default license is perpetual. An optional `--expires <ISO-date>` supports time-limited evaluation keys.

```powershell
node tools/license-keygen.mjs issue --private .operator/signer.dpapi --channel paddle
node tools/license-keygen.mjs issue --private .operator/signer.dpapi --channel usdc
```

The current release trusts the public key in `packages/core/src/trust.ts`. Its matching signer is in the ignored local `.operator/` directory, encrypted with Windows CurrentUser DPAPI. The command requires the Windows identity that initialized the signer. A source checkout contains only the public verifier.

For portable backup, supply a strong passphrase through `DLR_SIGNER_PASSPHRASE` from a password manager, then run the following command. Store the encrypted backup and its passphrase separately. The same `issue` command accepts the encrypted PEM on another machine when the passphrase is supplied.

```powershell
node tools/license-keygen.mjs backup --private .operator/signer.dpapi --out .operator/backup.pem
```

To establish a separate signing identity **before publishing its first release**, run `node tools/license-keygen.mjs init --dir <new-directory>` on Windows, copy only the resulting `trust.ts` into `packages/core/src/`, and rebuild both bundles. Changing an existing release's trust key affects previously issued licenses. Builds never generate or rotate a signer. Keys carry a random ID, version, product, tier, channel, issue time and optional expiry. Offline verification relies on the device clock and provides no centralized revocation.

The verification report includes release hashes and both store checklists. [Engineering and verification report](VERIFICATION.md)
