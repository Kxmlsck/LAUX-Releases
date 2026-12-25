# Security & Identity Separation

- **No source code:** do not push or upload source code, test suites, or private keys here.
- **Read identity (`LAUX Desktop Updater`):** GitHub App with **Device Flow** enabled, installed exclusively on `Kxmlsck/LAUX-Releases`, minimum permission **`Contents: Read-only`**. No client secret or PAT embedded in the desktop client.
- **Publish identity (`LAUX Release Publisher`):** separate GitHub App / protected environment (`release-approval`) with write permission strictly on `Kxmlsck/LAUX-Releases`, never exposed to pull requests or ordinary pushes on `Kxmlsck/Laux`.
- **Signing key custody:** the Ed25519 private signing key lives offline / inside the protected `release-approval` environment only.
- **Revocation:** removing a user's access to `Kxmlsck/LAUX-Releases` (or revoking their app authorization) prevents future checks and downloads immediately (fail-closed `401`/`403`/`404`).
- **Private reporting:** report vulnerabilities directly to the LAUX repository owner via private channel.
