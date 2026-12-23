---
type: Playbook
title: Post-Quantum Readiness
description: Threat model, hybrid TLS migration, and algorithm agility without custom crypto
tags: [playbook, security, cryptography, pqc]
status: stable
generated:
  by: agent/cursor
  at: 2026-12-07T09:00:00Z
---

# Post-Quantum Readiness

This playbook complements harness rule **`secrets-and-crypto-hygiene`**. It does not require immediate “quantum-safe” algorithms everywhere — it defines **phased** readiness.

## Threat model (practical)

| Risk | Meaning | Priority layers |
|------|---------|-----------------|
| **Harvest now, decrypt later** | Adversary stores ciphertext today; breaks keys later | Long-lived TLS, backups, exported DB dumps, API keys with years of validity |
| **Shor (future)** | Breaks RSA/EC **signatures and key exchange** | TLS certs, VAPID, self-signed P2P certs, JWT signing keys |
| **Grover (future)** | Halves symmetric security level | Prefer **AES-256** / ChaCha20; 128-bit symmetric minimum for new systems |

**Do not** implement ML-KEM or ML-DSA in application code. Use platform TLS stacks, CAs, and libraries that add **hybrid** modes.

## NIST direction (reference)

- **ML-KEM** (module-lattice KEM) for key establishment  
- **ML-DSA** for signatures  
- Production path is usually **hybrid**: classical + PQC in the same handshake (e.g. TLS 1.3 hybrids).

## Layered roadmap

1. **Inventory** — [Crypto inventory template](crypto-inventory-template.md) per repo; master roll-up in infra OKF.  
2. **Baseline** — TLS 1.2+ (prefer 1.3), HSTS, no secrets in git, encrypted backups, short-lived tokens.  
3. **Hybrid edge TLS** — Terminator (Traefik/nginx) upgrades when Go/OpenSSL support is stable; pilot one hostname first.  
4. **App signatures** — VAPID, custom PKI: rotate keys now; migrate algorithms when `web-push` / CA / OS support PQ.  
5. **Vendor VPN** — Tailscale / WireGuard: follow vendor PQ roadmap; do not fork WireGuard.
6. **SSH / deploy keys** — Classical Ed25519 today; inventory + rotation on infra OKF `ssh-and-deploy-keys` (consumer ops repos link there). PQ SSH when OpenSSH + all peers support negotiated PQ KEX.

## Symmetric and at-rest

- **AES-256** (or equivalent) for data at rest is sufficient for the Grover threat model.  
- Protect **key-encryption-keys** with rotation and separate storage from ciphertext.  
- GCS: prefer **CMEK** or client-side encryption (restic/borg) before upload.

## Web Push (VAPID)

VAPID today is typically **ECDSA**. Payload is usually non-sensitive; still **rotate** VAPID keys on a schedule. PQ push signatures wait on standards and library support — see harness `web-push-privacy`.

## Boundary

Concrete hostnames, Traefik labels, `BETTER_AUTH_SECRET`, and backup bucket names stay in **consumer** `okf/security/` inventories — not in this package.