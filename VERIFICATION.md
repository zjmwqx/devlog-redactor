# DevLog Redactor 1.0.0 — engineering and verification

Windows installation, build, test and packaging passed. **143 Vitest tests passed across six suites.** The Chrome ZIP ran offline in Chromium 145. The VSIX installed in VS Code 1.139.1 and passed a live clipboard and preview check.

## Release bundles

| Target | Release | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| Chrome Web Store | [MV3 ZIP](dist/devlog-redactor-chrome-v1.0.0.zip) | 32,167 | `177381cb6cd007b181f7c34952f705736307ab43478c4a76b10f201ea4b66068` |
| VS Code Marketplace | [VSIX](dist/devlog-redactor-vscode-v1.0.0.vsix) | 28,298 | `7c1b3ec10a57eb36816aa15eb42337979774a43caf9ad06b23b363458e58ccf6` |

PowerShell `Get-FileHash -Algorithm SHA256` independently matched both package digests. [Checksum file](dist/SHA256SUMS.txt)

## Architecture

- **Shared TypeScript core** detects structured credentials, credentialed URLs, PEM blocks, PII and high-entropy assignments. Overlapping detections are merged before replacement. Per-type numbering preserves repeated values within a log or across a batch. Recognized opaque credentials are also masked when echoed as standalone tokens.
- **Output** includes redacted text and occurrence counts. The prompt generator uses variable-length Markdown fences. Pro adds custom regexes, editable templates, three named prompt presets, audits and multi-file or folder ZIPs. Numbered export filenames prevent original paths from appearing in archives.
- **Local execution** uses a dedicated worker per operation in each extension. The VS Code adapter runs in the UI extension host and stores the license in SecretStorage. Chrome uses local browser storage, zero host permissions and `connect-src 'none'`. Selection access runs only on request.
- **Offline licensing** uses RSA-3072 with SHA-256. Both clients verify signed claims before enabling Pro. Lifetime keys omit expiry. Paddle and USDC orders use the same operator CLI. The release signer is protected by Windows DPAPI in the ignored local `.operator/` directory. Packages contain only public verification material.

## Windows verification

Node 24.14.0, npm 11.9.0, TypeScript 5.9.3, Vitest 3.2.6 and vsce 3.6.2. The managed PowerShell shell used `npm.cmd` and a writable workspace-local install cache.

| Check | Result |
| --- | --- |
| `npm.cmd install`, `npm.cmd run build`, `npm.cmd test`, `npm.cmd run package` | Passed. All three TypeScript projects compiled with zero errors. |
| Detection, correlation and prompts | 93 tests covered built-in patterns, multiline secrets, dotenv entropy and allowlisting, overlap, home paths, cross-file echoes, numbering and Markdown formatting. |
| Licensing and workflows | 33 tests covered ephemeral signers, wrong tier, expiration, tampering, both payment channels, DPAPI issuance, encrypted backup recovery, Pro gates and sanitized exports. |
| Targets and editor commands | 17 tests covered permissions, CSP, icons, file handling, worker timeout and the registered VS Code commands. |
| Chromium | The extracted release ZIP previewed redacted text, copied a prompt and rejected an invalid key with networking offline. A separate copy using an ephemeral public key passed Pro activation, settings persistence, custom rules, GitHub Issue formatting, audit download and ZIP export. Zero HTTP(S) requests were observed from the exercised pages. |
| VS Code | Installed the release VSIX into an isolated profile. The selection command activated the installed extension and copied the expected prompt. The preview command opened a separate unsaved document and preserved the original. All six commands were registered. |
| Archive inspection | Reopened both archives and verified their exact file inventories. Checked the 128×128 Chrome icon, packaged privacy files, network-client patterns, provider credential literals and private-key headers. |

## Publishing checklist

**Chrome Web Store**

- [ ] Upload the verified Chrome ZIP through the seller's developer account.
- [ ] Supply screenshots, support contact and a public privacy-policy URL. The packaged policy is ready to post. [Chrome privacy policy](packages/chrome-extension/PRIVACY.md)
- [ ] Complete the single-purpose and data-use disclosures. Explain `activeTab` and `scripting` for selected text, and `storage` for local settings and activation. Disclose the $29 optional upgrade and give reviewers a private evaluation key.
- [ ] Confirm distribution settings and submit for review.

**VS Code Marketplace**

- [ ] Confirm ownership of publisher ID `devlog-redactor`. If the seller uses another publisher ID, change the manifest, repackage and record the replacement hash.
- [ ] Confirm listing details, support and privacy links, and the Free/Pro description. Upload the verified VSIX in the publisher dashboard.
- [ ] Install the published version in a clean profile and repeat selection copy, preview and activation.

**Commercial launch** — Configure the seller's $29 Paddle product and USDC payment instructions, back up the signing identity, and verify one purchase-to-activation flow per channel. Store publication and live transactions are pending. [Operator instructions](README.md)

