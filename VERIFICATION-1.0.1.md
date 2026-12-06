# DevLog Redactor 1.0.1 verification

| Package | Bytes | SHA-256 |
| --- | ---: | --- |
| [Chrome MV3 ZIP](dist/devlog-redactor-chrome-v1.0.1.zip) | 32,318 | `4dfe439a57cf90c5c639be40e3e23f6a72405f780f10a8f66b423ab53162c64e` |
| [VS Code Marketplace and Open VSX VSIX](dist/devlog-redactor-vscode-v1.0.1.vsix) | 28,696 | `8dc6618ad63cd71d07a0cd05d2f1d4d760ce7c29ae9cb20f7e18d25a0b7f1e9e` |

Independent SHA-256 checks passed for both 1.0.1 archives and both archived 1.0.0 releases. [Checksum manifest](dist/SHA256SUMS.txt)

## Functional checks

| Check | Result |
| --- | --- |
| Windows build and packaging | `npm.cmd run package` passed using Node 24.14.0, npm 11.9.0 and vsce 3.6.2. All three TypeScript projects compiled. Packaging reopened both archives and checked their inventories, credentials and network-client patterns. |
| Vitest 3.2.6 | **148 passed across six suites**. Redaction 79, correlation 6, prompts 8, license and workflows 34, targets 12, editor commands 9. Tests covered PayPal CLI issuance to a private delivery file, legacy Paddle and USDC signatures, Free redaction, Pro gates, and cancellation or failure to open the browser. |
| Chromium 145.0.7632.6 | Loaded the extracted release ZIP, redacted a repeated email, copied a prompt and rejected an invalid key. The popup made zero HTTP(S) requests before the purchase gesture. One click opened one tab at the exact product URL, with an empty referrer and no opener. Playwright fulfilled that navigation locally. |
| Chromium Pro | A separate copy of the same bundles used an ephemeral verifier for PayPal activation. The browser persisted activation and settings across reload, applied a custom rule and issue template, and exported a counts-only audit and a correlated two-file ZIP. The test observed zero HTTP(S) requests. |
| VS Code 1.139.1 | Installed the release VSIX in a fresh profile. All seven commands registered. Selection copy wrote the expected prompt to the clipboard and preview opened a redacted untitled document beside the original. The purchase command handed the exact URL once to the profile's configured external browser, a local capture executable. |
| Signing identity | The CLI decrypted the existing DPAPI signer in memory and compared its derived public key to the source verifier. They matched. All eight packaged popup, editor and worker bundles across 1.0.0 and 1.0.1 contain that same verifier. The check issues no license. |
| Chrome permissions | Compared the two published-format manifests. Both declare exactly `activeTab`, `scripting` and `storage`, zero host permissions and the same extension-page CSP including `connect-src 'none'`. The visible popup, privacy policy and listing passed the brand-copy regression check. |

## Store metadata and fulfillment

The VSIX identifies the extension as `devlog-redactor.devlog-redactor@1.0.1` with engine `^1.90.0`, category `Other` and Free installation. Inspection of the JSON and VSIX XML confirmed the native installation target, product homepage, entry point, README, license and icon. The VSIX README and both purchase controls point to the same product page. [Product page](https://buy.sicbot.cn/devlog-redactor)

The existing publisher ID is used for both editor registries. Marketplace publisher authority and Open VSX namespace authority still need owner confirmation. The PayPal recipient is unknown. The candidate USDC receiving addresses and fulfillment email await owner confirmation before publication. Verification covered the local purchase handoff and offline fulfillment code. Live checkout, store submission and payment processing were outside this run. [Operator fulfillment instructions](README.md#operator-fulfillment) · [Chrome store copy](packages/chrome-extension/STORE-LISTING.md)

## Repeat the checks

Run these from the project root on Windows. Chromium smoke uses an installed Playwright module and its matching Chromium binary. Set `PLAYWRIGHT_MODULE` or `CHROMIUM_EXE` to an installed path when needed. VS Code smoke uses the installed `code.cmd`, the .NET Framework C# compiler for its URL capture executable and an isolated profile under `.verify`.

```powershell
npm.cmd test
npm.cmd run package
node tools/license-keygen.mjs check --private .operator/signer.dpapi
node tools/smoke-chromium.cjs
powershell.exe -NoProfile -ExecutionPolicy Bypass -File tools/smoke-vscode.ps1
```

The managed Windows environment required the test profile's Chromium sandbox switch to start the VS Code renderer. The test pre-authorizes only the product URL in that profile so the extension-test host can hand it to the capture executable.
