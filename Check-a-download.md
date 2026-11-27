# Check a download

A release contains the installers, `SHA256SUMS`, and `SHA256SUMS.bundle`. The bundle is a keyless [cosign](https://docs.sigstore.dev/cosign/signing/overview/) signature from the release workflow.

Put the files in one directory. Replace `vX.Y.Z` with the tag you downloaded.

```bash
cosign verify-blob \
  --bundle SHA256SUMS.bundle \
  --certificate-identity "https://github.com/RumenDamyanov/chess-app/.github/workflows/release.yml@refs/tags/vX.Y.Z" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  SHA256SUMS

sha256sum -c SHA256SUMS
```

The bundles are not signed with an Apple Developer ID and are not Authenticode-signed. macOS Gatekeeper and Windows SmartScreen will warn. The macOS app is ad-hoc signed so a download is not reported as damaged.
