# HC Universal v9.0 — Suite Clínica UCI 100% Local, Cifrada y Auditada

- **Versión Oficial:** `v9.0` (Release Mayor Certificado 360° · **336/336 pruebas forenses PASS**)
- **Paquete:** `HC_Universal_v9.0_Publico.zip` (`HC_Universal_v9.0_release/`)
- **Dirección Local Cifrada:** `https://127.0.0.1:8443`
- **Criptografía (0% RSA):** TLS 1.3 exclusivo · ECDSA P-384 / SHA-384 (180 días) · Bóveda Total `vault/` con Argon2id (64 MiB) + AES-256-GCM (AEAD/AAD) · Respaldos Incrementales `.hcvault` Delta · Autoría PGP Ed25519 + Sello Intrínseco HMAC-SHA384
- **Arranque Dual Sin Permisos Especiales:** 100% funcional en Windows, Linux y macOS sin administrador, sin `sudo`, sin `root` y sin PowerShell Bypass (auto-detección **Modo Corporativo / Hospitalario** vs. **Modo PC Personal**)
- **Cumplimiento Legal:** Ley 1581 de 2012 (Habeas Data), Ley 23 de 1981 (Ética Médica), Resolución 1995 de 1999 y HIPAA Safe Harbor

---

## ¿Qué es HC Universal v9.0?

**HC Universal v9.0** es una suite clínica 100% local para médicos de cuidado intensivo (UCI) y hospitalización diseñada para trabajar con **cero exposición de datos de pacientes**:

1. **Privacidad Híbrida 100% Local (3 Capas):** consolida historias clínicas extensas (500+ páginas, laboratorios, imágenes, cultivos, balances, monitoría Swan-Ganz de 30 variables e Índice Vasopresor-Inotrópico VIS) ocultando automáticamente datos del paciente, acompañantes en prosa libre, clínica y personal antes de usar cualquier IA (lista blanca de epónimos médicos + Candado Habeas Data `HTTP 422`).
2. **Separación Blindada `casos/` vs. `vault/` + Respaldos `.hcvault` Delta:** mantiene tus archivos crudos offline intactos en `hc_datos/casos/` (jamás salen a internet ni entran a Git) y cifra todo el estado clínico en `vault/` con nombres anónimos en disco, 3 modos de bóveda y sincronización incremental cifrada (`.hcvault` delta AEAD con rechazo inmediato ante alteración).
3. **Motores Clínicos y Farmacovigilancia en Tiempo Real:** verificación fuente-vs-borrador para Swan-Ganz (`<= 24 h` y detección dinámica de ECMO VA), cálculo VIS (Gaies) estricto por cláusula, aislamiento total por cama (`targetCama` / `alertsSeq`) en los Boxes Rojo (Farmacovigilancia) y Verde (Hallazgos Críticos), Bitácora Cronológica del Turno, Pre-Aval / Editor Pantalla Completa / Checklist Interactivo del Plan y **Entrega de Turno SBAR** individual o multi-paciente lista para Excel, LibreOffice o LibreWolf.

> **Aviso Médico-Legal:** HC Universal v9.0 es una herramienta de apoyo documental y vigilancia clínica. No diagnostica, no prescribe y no sustituye el criterio ni el examen en cabecera del médico tratante.

---

## Guía Paso a Paso "Para Dummies" (Sin Conocimientos Técnicos)

No necesitas saber programar ni pedir claves de administrador al área de sistemas.

### Paso 1 — Descargar y Descomprimir
1. Crea una carpeta limpia en tu Escritorio o en Documentos llamada `HC_Universal_v9`.
2. Descarga **`HC_Universal_v9.0_Publico.zip`** desde la sección **Releases** y guárdalo dentro de esa carpeta.
3. Descomprímelo:
   - **Windows:** clic derecho sobre el `.zip` → **Extraer todo...** → **Extraer**.
   - **Linux:** clic derecho sobre el `.zip` → **Extraer aquí**.
   - **macOS:** haz doble clic sobre el `.zip`.
4. Abre la carpeta extraída (`HC_Universal_v9.0_release`).

### Paso 2 — Abrir el Programa (elige tu computador)

#### Windows (Windows 10 / 11 — sin permisos de administrador ni PowerShell Bypass)
1. Haz doble clic en **`HC_Universal_Windows.bat`**.
2. Si aparece una pantalla azul (*"Windows protegió su PC"*): haz clic en **Más información** → **Ejecutar de todas formas**.
3. Verás el progreso en la ventana negra (1 a 3 minutos la primera vez). En equipos hospitalarios con EDR entra automáticamente en **Modo Corporativo** limpio; en tu PC personal instala el entorno completo.
4. Cuando termine, se abrirá sola tu página en `https://127.0.0.1:8443`. **No cierres la ventana negra** mientras trabajas (ciérrala al terminar tu turno).

#### Linux (Ubuntu, Debian, Mint, Fedora, Arch — sin `sudo` / sin `root`)
- **Forma fácil (doble clic):** haz doble clic en **`Iniciar_HC_Universal_Linux.desktop`** (si pregunta *"¿Permitir lanzar?"*, elige **Permitir y lanzar**).
- **Forma por terminal (2 líneas):** clic derecho dentro de la carpeta → **Abrir en una terminal**, pega esto y presiona Enter:
  ```bash
  chmod +x HC_Universal_Linux.sh
  ./HC_Universal_Linux.sh
  ```

#### macOS (MacBook / iMac M1–M4 o Intel — sin `sudo`)
1. Haz **clic derecho** (o `Control + clic`) sobre **`HC_Universal_Mac.command`** → **Abrir** → confirma **Abrir**.
2. Si macOS lo bloquea por cuarentena de descarga, abre **Terminal** en esa carpeta y ejecuta una sola vez:
   ```bash
   xattr -d com.apple.quarantine HC_Universal_Mac.command && chmod +x HC_Universal_Mac.command && ./HC_Universal_Mac.command
   ```

### Paso 3 — Quitar el Aviso de Certificado HTTPS (solo la primera vez)
1. Al abrir `https://127.0.0.1:8443`, si el navegador muestra *"Tu conexión no es privada"*, pulsa **Configuración avanzada** → **Continuar a 127.0.0.1 (no seguro)** solo esta primera vez.
2. Baja al pie de la página y pulsa el botón verde **"Instalar / Verificar Certificado"**.
3. Cierra y vuelve a abrir el navegador (en Brave escribe `brave://restart` y presiona Enter). Verás el candado seguro **TLS 1.3**.

### Paso 4 — Activar tu Bóveda Cifrada
La primera vez que entres, elige tu modo en 1 clic:
- **PC Propio (Recomendado — Sin aprender claves):** desbloqueo automático ligado al llavero del equipo, cifrado AES-256-GCM en disco y nombres anónimos. **Escanea el código QR de Recuperación** con tu teléfono por si algún día cambias de equipo.
- **Clave Maestra (ideal para USB):** clave de 6+ caracteres derivada con Argon2id (64 MiB) + QR de Recuperación + respaldos incrementales **`.hcvault` delta**.
- **Turno Efímero (PC público de UCI):** llave solo en RAM + **QR de Continuidad anti-apagón**. Al finalizar tu turno pulsa **Finalizar turno y destruir datos**.
- **Bloqueo instantáneo al levantarte:** pulsa **Bloquear** o presiona **`Ctrl + Shift + L`**.

### Paso 5 — Instalar la Extensión Puente v9.0 (para tu IA web en 1 clic)
- **Brave / Chrome / Edge / Opera / Vivaldi:** descomprime `extension_puente_v9.0.zip` en una carpeta fija → abre `brave://extensions` (o `chrome://extensions`) → activa **Modo de desarrollador** → quita versiones anteriores → pulsa **Cargar descomprimida** y elige `extension_puente`.
- **Firefox / Zen / LibreWolf:** descomprime `extension_puente_firefox_v9.0.zip` → abre `about:debugging#/runtime/this-firefox` → **Cargar complemento temporal** → elige `extension_puente_firefox/manifest.json`.
- Regresa a `https://127.0.0.1:8443` y presiona `Ctrl + F5`.

### Paso 6 — Uso en Ronda UCI (4 pasos)
1. Selecciona clínica e intervalo de camas (ej. `UCI 1-24`) → **Crear camas e ir al Paso 2**.
2. Selecciona una cama, arrastra PDFs / ODT / Excel / imágenes / texto → **Consolidar y Anonimizar** (verifica 0 fugas).
3. Genera **Historia Clínica**, **Evolución Día** o **Evolución Noche**, revisa en el **Editor Pantalla Completa / Checklist Plan** y pulsa **Aprobar y Dar Aval Final**.
4. Al cerrar turno, abre **Entrega de Turno (Cuadro SBAR)** → **Generar tabla SBAR de todos los pacientes** → **Copiar tabla (Excel / LibreOffice)** o descarga `.tsv` / `.html` / `.docx`.

---

## Reconstrucción, Empaquetado y Auditoría Forense (Carpeta Completa)

`HC_Universal_v9.0_Completa.zip` incluye el código fuente íntegro (`hc_server_v9_0.py`), el compilador reproducible (`build_hc_universal_v9_0.py`), la suite forense de **336 escenarios** (`test_suite_v9_0.py`), `.gitattributes` y el workflow de CI (`.github/workflows/ci.yml`):

```bash
sha256sum -c SHA256SUMS.txt
sha384sum -c SHA384SUMS.txt
python3 -m py_compile hc_server_v9_0.py build_hc_universal_v9_0.py test_suite_v9_0.py
PYTHONPATH=. python3 test_suite_v9_0.py
python3 build_hc_universal_v9_0.py --package
```

---

## Certificación de Autenticidad e Integridad Criptográfica

1. **Verificar sumarios SHA-256 y SHA-384 (todos los archivos a la vez):**
   - **Linux:** `sha256sum -c SHA256SUMS.txt && sha384sum -c SHA384SUMS.txt`
   - **macOS:** `shasum -a 256 -c SHA256SUMS.txt && shasum -a 384 -c SHA384SUMS.txt`
   - **Windows (PowerShell):** `Get-FileHash .\HC_Universal_Windows.bat -Algorithm SHA256`
2. **Verificar firma PGP Ed25519 del autor (0% RSA):**
   ```bash
   gpg --import hc_universal_pgp_public.asc
   gpg --fingerprint CE08EC70EE5749E2
   gpg --verify SHA384SUMS.txt.asc SHA384SUMS.txt
   gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
   ```
   *(En iPhone con **PGPony**: importa `hc_universal_pgp_public.asc`, selecciona `SHA384SUMS.txt` y su firma `.sig`/`.asc` → Compartir → PGPony → confirma **Valid** con huella `532C450FE3A4E7CE3D04D2CBCE08EC70EE5749E2`.)*
3. **Verificación en vivo:** abre **Auditoría Cripto** en `https://127.0.0.1:8443` (`/api/v1/security/integrity`) y confirma `ok: true`, `crypto_rsa_free: true`, `pgp_intrinsic_seal_verified: true` y Key ID `CE08EC70EE5749E2`.

### Sello Intrínseco de Autoría PGP (`v9.0`)
- **PGP Key ID:** `CE08EC70EE5749E2` · **Fingerprint:** `532C450FE3A4E7CE3D04D2CBCE08EC70EE5749E2`
- **Sello Intrínseco HMAC-SHA384 (`OFFICIAL_AUTHOR_INTRINSIC_SEAL_SHA384`):** `c53d54fa159e4904e366913c506171c0d01bcd096f7c5ee0aade9b2e514a59379ca190d6012db84e7be03fb447804055`

### Tabla de Integridad — SHA-256 y SHA-384 por Archivo

| Archivo | SHA-256 | SHA-384 (prefijo) |
| --- | --- | --- |
| `HC_Universal_Windows.bat` | `286ec6fbcce4cf56930d2f0c82fe62a8597889f281e8943f00226bffed8a5320` | `7290b9b4d2abf363f9fe56aec70194fc...` |
| `HC_Universal_Linux.sh` | `1efd01e26e6581b3ea9353fcc2d34cdfe9c49e7e27bfe6402a9eed73da444bb1` | `0d62d1cf5d65a3530df3d5e5f13cbf8e...` |
| `HC_Universal_Mac.command` | `1efd01e26e6581b3ea9353fcc2d34cdfe9c49e7e27bfe6402a9eed73da444bb1` | `0d62d1cf5d65a3530df3d5e5f13cbf8e...` |
| `Iniciar_HC_Universal_Linux.desktop` | `9ddb146970a9c5987a4d8d937f725be316e11fd9c9055c2d167b73e25736fc37` | `e6eddbfe56b749bfa1c56259247d90a2...` |
| `Actualizar_HC_Universal_Windows.bat` | `2cee5980c1a9d0e629c4d51441d43d62b2f450ec137655688db28dbac7f8420e` | `ff059cb2f83be70ed5d436d3bfdd67a8...` |
| `Actualizar_HC_Universal_Linux.sh` | `fd35f99ffb474537d226dfd74d5cd8669b376e493d75f20d1a92bcab7fe7d624` | `336feb78569fc07f372f0ea463629a0e...` |
| `Actualizar_HC_Universal_Mac.command` | `fd35f99ffb474537d226dfd74d5cd8669b376e493d75f20d1a92bcab7fe7d624` | `336feb78569fc07f372f0ea463629a0e...` |
| `certificados_tls_v9.0.zip` | `1b924d52f7f377b8d5dc02b483b9764e5823296bf23eca3b994cce5763033285` | `2dbf6b5056143c47afb4e0a981759db6...` |
| `extension_puente_v9.0.zip` | `c01ebab07807cef1dd5010ff7555813e1e4fc011988f6b036affd0959c811959` | `c5561a85bef926038cbd80c6d6d90fe0...` |
| `extension_puente_firefox_v9.0.zip` | `901fd7e5ed7cfe2fe7198f1667b9ae64bf1a42c5558c72f8d2f86409e6c840b1` | `9eeb9324ab7c4d417346ae4199f97404...` |
| `PROMPT_ASISTENTE_MEDICO_v9.0.md` | `ef1eef09e83b0116e8b1559a904fc234576928df42c4b716d9d9875c29125938` | `8d5f2a446a7bc2d10e7c1b8fc05a9c5c...` |
| `META_PROMPT_ACTUALIZAR_SKILL_v9.0.md` | `4930b44e88c741a23ffaff64ca414bc60202d52b75f7fbe9cbf66f32a0543189` | `4d7b327d3ed7256c0f8e1d230b805c32...` |
| `CHANGELOG.md` | `23831f0c2a13d55529d544eb04815c39584f154705f68d6be229a59164300732` | `be0987a28564097bfae2e77d1b34b770...` |
| `.gitignore` | `c70732cecfe51a03fcd69a9f4fc64becaf45343a3a2c0700c1db4be3eef7a65d` | `ed3ac773a6cce55efa8d35b6052bb3c0...` |
| `LICENSE` | `78655f8916fad68193ce5f0da8dfae6b10022b65af13d7777a9c080a7d00bb5e` | `7fed78f05132ede6a880de2b8094307d...` |
| `hc_universal_pgp_public.asc` | `661f3850b2fdcfec419095528798d038ae2eec125c56479a066666672d21b638` | `10590e286833a9b722ad9d98f3a3d008...` |
| `hc_universal_pgp_public_pq_rfc9580.asc` | `dd46a7d6d0084496f1d9c7dfa1093d46919d415c62e0b701354954eae97ea9d1` | `085bf2e629e0b7b8a0400a79cf05db4d...` |
| `SECURITY.md` | `2c33cb3ab6a2600c1e9cb82dc03747920eb6125b026e68360fd56c14aa5e9ecf` | `b7fcc955da800c48fe2dd8ecb1c740c5...` |
| `GITHUB_PUBLICACION_v9.0.md` | `edc36b701f433d4c022cc43b31f55f10ec2709435e4e1b6394cc22366699950c` | `c04bfc2b54bd1c8c01f7014a40aaae27...` |

### Clave Pública PGP Oficial (Ed25519 / Cv25519 — 0% RSA)
- **Identidad:** `N.Public <n.public465@passmail.com>`
- **Key ID:** `CE08EC70EE5749E2` · **Fingerprint:** `532C450FE3A4E7CE3D04D2CBCE08EC70EE5749E2`
- **SHA-256 de `hc_universal_pgp_public.asc`:** `661f3850b2fdcfec419095528798d038ae2eec125c56479a066666672d21b638`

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
