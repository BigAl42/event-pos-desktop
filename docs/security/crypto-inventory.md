# Crypto inventory — kassensystem

Data class **C** (POS P2P sync). No OKF tree — docs under `docs/security/`.

| Asset | Exposure | TLS / crypto | Secrets | Rotation |
|-------|----------|--------------|---------|----------|
| WebSocket sync | LAN / known peers | TLS with self-signed leaf | `identity.p12` in app data | [pki-lifecycle.md](pki-lifecycle.md) |
| Cert pin | PWA / clients | SHA-256 of DER cert | stored in client config/UI | user confirms pin change |
| Local SQLite | device | OS filesystem | n/a | device backup policy |

**Owner:** kassensystem maintainer. **Next review:** 2027-12-07.