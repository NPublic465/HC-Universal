# Política de Seguridad y Rotación Criptográfica — HC Universal v9.0

> **Trust Anchor Oficial (desde 2026-12-29):** **`HC Universal v9.0`** es el nuevo punto de confianza criptográfica raíz del proyecto. Todas las versiones anteriores (`< v9.0`) y la clave PGP previa (`B34A238E1948A05E`) quedan **formalmente deprecadas / revocadas**.

---

## 1. Claves PGP Oficiales (Doble Publicación v4 + v6 Post-Cuántica y Revocación)

| Estado | Formato / Algoritmo | Identidad | Key ID | Fingerprint | Archivo / Uso |
| --- | --- | --- | --- | --- | --- |
| **ACTIVA PRIMARIA (`v9.0+`)** | OpenPGP v4 · Ed25519 (EdDSA) / Cv25519 (0 % RSA) | `N.Public <n.public465@passmail.com>` | `CE08EC70EE5749E2` | `532C450FE3A4E7CE3D04D2CBCE08EC70EE5749E2` | `hc_universal_pgp_public.asc` · Compatible 100 % con GitHub, GnuPG (`gpg`), PGPony y HC Universal (expira `2028-12-29`) |
| **ACTIVA SECUNDARIA POST-CUÁNTICA (PQ)** | OpenPGP v6 (RFC 9580) · Ed25519 + X25519 + **ML-KEM-1024+X448** | `N.Public <n.public465@passmail.com>` | `97C01C6BB7B2012B` | `97C01C6BB7B2012B4B78F43066CB0FCA97331CABD2E46463F53FC6CC786F82F3` | `hc_universal_pgp_public_pq_rfc9580.asc` · Verificable con **PGPony**, **Sequoia (`sq`)** y **OpenPGP.js v6** (preparación Post-Cuántica) |
| **REVOCADA / CORRUPTA** | OpenPGP v4 · Ed25519 | `Npublic57 <h.pout003@passmail.com>` | `B34A238E1948A05E` | `7D7AA49BF49E6772640E6805B34A238E1948A05E` | **NO CONFIAR.** Revocada por corrupción el `2026-12-29` y bloqueada en código (`REVOKED_PGP_KEY_IDS` / `REVOKED_PGP_FINGERPRINTS`) |

### Hashes Oficiales de las Dos Claves Públicas (`v9.0`)
- **`hc_universal_pgp_public.asc` (Primaria v4 Ed25519 — `CE08EC70EE5749E2`):**
  - SHA-256: `661f3850b2fdcfec419095528798d038ae2eec125c56479a066666672d21b638`
  - SHA-384: `10590e286833a9b722ad9d98f3a3d008e42f70c2c3b97193f669e13325fdfd4a157ed4f292ab669cfc68533c748f4162`
  - Clave pública cruda Ed25519 (32 B): `283394140b8c3b1deb9368275988d61f790ec5148603b4e6eafee7779b0fff5e`
- **`hc_universal_pgp_public_pq_rfc9580.asc` (Secundaria Post-Cuántica v6 RFC 9580 — `97C01C6BB7B2012B`):**
  - SHA-256: `dd46a7d6d0084496f1d9c7dfa1093d46919d415c62e0b701354954eae97ea9d1`
  - SHA-384: `085bf2e629e0b7b8a0400a79cf05db4d939b2e93d0b3819ed8b47b6a1513c21f168bdb1c0d856b096f45ba3759790014`

---

## 2. Bloques ASCII-Armored Oficiales

### Clave Primaria OpenPGP v4 (Ed25519 / Cv25519 — `CE08EC70EE5749E2`)
```text
-----BEGIN PGP PUBLIC KEY BLOCK-----
Comment: PGPony - PGPony.app

xjMEazO6sRYJKwYBBAHaRw8BAQdAKDOUFAuMOx3rk2gnWYjWH3kOxRSGA7Tm6v7nd5sP/17NI04u
UHVibGljIDxuLnB1YmxpYzQ2NUBwYXNzbWFpbC5jb20+wnwEExYIACQFAmszurECGwMCGQEECwkI
BwQVCgkIBBYCAwECHgEFCQPDD8AACgkQzgjscO5XSeL52gEA6tnHvl63m4gJR7XO3/ELvfHjy8UD
mfcSYREGUGcvRscBAKOQ4XD+V17/B2aMEm5OSaZvfp9rY9yOtuDYb1HWpYsOzjgEazO6sRIKKwYB
BAGXVQEFAQEHQFVkmvwZ9McwS+pNK9SBWnQJz/D1r38wE9xhr/ORgn1kAwEIB8JnBBgWCAAPBQJr
M7qxAhsMBQkDww/AAAoJEM4I7HDuV0niHl8A+wWm8Xte5sTzv7YV/mNBxYWyXcEyafqPE7zH/YoP
/TcGAQDNRwJvFxTnHiWL42HA2f6rNmlEGzvB0rzBjbvV4HPZDw==
=BHBv
-----END PGP PUBLIC KEY BLOCK-----
```

### Clave Secundaria Post-Cuántica OpenPGP v6 (RFC 9580 · Ed25519 + X25519 + ML-KEM-1024+X448 — `97C01C6BB7B2012B`)
```text
-----BEGIN PGP PUBLIC KEY BLOCK-----
Comment: PGPony - PGPony.app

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
=bEj+
-----END PGP PUBLIC KEY BLOCK-----
```

---

## 3. Política sobre Releases Anteriores (`< v9.0`)

Por estándar de integridad de cadena de suministro (inmutabilidad de artefactos históricos):
- Los archivos `.zip` de releases anteriores (`v5.3`–`v8.6`) **no se sobrescriben silenciosamente**, para preservar trazabilidad auditable.
- Se recomienda a todos los usuarios **migrar inmediatamente a `v9.0`** (vía `HC_Universal_v9.0_Actualizador.zip` o instalación limpia desde `HC_Universal_v9.0_Publico.zip`) y verificar los sumarios con la clave activa **`CE08EC70EE5749E2`** (o su equivalente Post-Cuántica **`97C01C6BB7B2012B`** en PGPony/Sequoia).

---

## 4. Verificación Criptográfica de Releases Oficiales

```bash
# Opción 1 (Universal: GitHub, GnuPG, PGPony) — Clave Primaria v4 Ed25519
gpg --import hc_universal_pgp_public.asc
gpg --fingerprint CE08EC70EE5749E2
# Esperado: 532C 450F E3A4 E7CE 3D04  D2CB CE08 EC70 EE57 49E2
gpg --verify RELEASE_v9.0_SUMARIOS.txt.asc RELEASE_v9.0_SUMARIOS.txt
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
gpg --verify SHA384SUMS.txt.asc SHA384SUMS.txt

# Opción 2 (Post-Cuántica RFC 9580: Sequoia `sq` / PGPony) — Clave Secundaria v6 PQ
sq inspect hc_universal_pgp_public_pq_rfc9580.asc
sq verify --signer-file hc_universal_pgp_public_pq_rfc9580.asc --signature-file RELEASE_v9.0_SUMARIOS.txt.pq.asc RELEASE_v9.0_SUMARIOS.txt

# Verificación de integridad de todos los archivos extraídos
sha256sum -c SHA256SUMS.txt
sha384sum -c SHA384SUMS.txt
```

En tiempo de ejecución, abre **`https://127.0.0.1:8443/api/v1/security/integrity`** y confirma:
- `ok: true`, `crypto_rsa_free: true`
- `author_pgp.key_id == "CE08EC70EE5749E2"`, `author_pgp.is_revoked == false`
- `server_integrity.pgp_intrinsic_seal_verified == true`

---

## 5. Garantías Criptográficas y Reporte de Vulnerabilidades (0 % RSA · 0 % PHI)

- **Transporte local:** TLS 1.3 exclusivo (`ECDSA P-384 / SHA-384`, 180 días, 0 % RSA).
- **Bóveda cifrada (`vault/`):** Argon2id (64 MiB) + AES-256-GCM AEAD + bloqueo anti-fuerza bruta `HTTP 429` + fail-closed `HTTP 423`.
- **Protección recomendada en GitHub:** activar *Repository Rulesets* en `main` (bloquear *force-push* y borrado) y en etiquetas `v*` (tags inmutables).
- **Reporte de vulnerabilidades:** **NUNCA** adjuntes PHI, `hc_datos/`, `casos/`, `vault/`, `*.hcenc`, `*.hcvault`, `*.pdf` ni llaves privadas; utiliza únicamente casos 100 % sintéticos.
