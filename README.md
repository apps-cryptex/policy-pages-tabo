# Policy pages (static HTML)

These files are meant to be deployed (for example to GitHub Pages) and linked from the app via `PolicyUrls` in `lib/core/constants/policy_urls.dart`.

## Files

- `index.html`
- `privacy-policy.html`
- `terms-of-service.html`
- `cookie-policy.html`
- `account-deletion-policy.html`
- `community-guidelines.html`

## Store checklist and compliance docs

Release and disclosure work is tracked in the repo under **`docs/compliance/`**, including:

- [`docs/compliance/STORE_SUBMISSION_POLICY_CHECKLIST.md`](../docs/compliance/STORE_SUBMISSION_POLICY_CHECKLIST.md)
- [`docs/compliance/PRIVACY_DATA_MATRIX.md`](../docs/compliance/PRIVACY_DATA_MATRIX.md)
- [`docs/compliance/STORE_COMPLIANCE.md`](../docs/compliance/STORE_COMPLIANCE.md)

## Deploying (GitHub Pages example)

1. Create a dedicated repository (example: `tabo-policies`).
2. Upload all HTML files from **this folder** to the repository root.
3. Enable GitHub Pages (deploy from branch `main` / root).
4. Copy the public URL, for example: `https://YOUR_GITHUB_USERNAME.github.io/tabo-policies`
5. Set `PolicyUrls.baseUrl` in `lib/core/constants/policy_urls.dart` to that origin.

## Store submission notes

- Use the privacy policy URL in both App Store Connect and Google Play Console.
- Use `account-deletion-policy.html` for Play’s data deletion section where applicable.
- Ensure the same links are reachable in-app (Privacy Settings → legal pages).
