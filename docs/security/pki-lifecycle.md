# PKI lifecycle (Tauri TLS)

Implementation: `src-tauri/src/tls.rs`.

## Current design

- **RSA 2048** self-signed leaf, PKCS#12 at `<instance>/tls/identity.p12`.
- **Validity:** ~10 years (`3650` days from creation).
- **Pin:** SHA-256 fingerprint of DER cert; clients must trust pin via [SyncStatusView](../../src/components/SyncStatusView.tsx).

## Risks

- Long-lived **RSA-2048** is vulnerable to future Shor-style attacks; harvest-now-decrypt-later is low for LAN P2P but pins may outlive sensible cert TTL.
- Compromise of `identity.p12` + password in app config allows impersonation until pin rotated.

## Renewal procedure

1. **Planned:** delete `identity.p12` on one kasse (or add explicit "rotate cert" command when implemented) so `ensure_identity_and_fingerprint` regenerates.
2. Display new fingerprint in UI; update peer devices / PWA pins before deleting old cert on peers.
3. **Compromise:** rotate immediately on all affected registers; treat old pin as hostile.

## Roadmap (Phase C)

- Shorter TTL (e.g. 1–2 years) when rotation UX is smooth.
- Prefer **ECDSA P-256** or **ed25519** when OpenSSL/rustls stack supports without breaking Tauri `native_tls`.
- Post-quantum hybrid only when `rustls`/platform documents PQ for your target OS builds.

See also [APP_OVERVIEW.md](../../APP_OVERVIEW.md) sync section.