# HC Universal v9.0 — Suite Clínica UCI 100% Local, Cifrada y Auditada

- **Versión Oficial:** `v9.0` (Release Mayor Certificado 360° · **334/334 pruebas forenses PASS**)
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

`HC_Universal_v9.0_Completa.zip` incluye el código fuente íntegro (`hc_server_v9_0.py`), el compilador reproducible (`build_hc_universal_v9_0.py`), la suite forense de **334 escenarios** (`test_suite_v9_0.py`), `.gitattributes` y el workflow de CI (`.github/workflows/ci.yml`):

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
   gpg --fingerprint B34A238E1948A05E
   gpg --verify SHA384SUMS.txt.asc SHA384SUMS.txt
   gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
   ```
   *(En iPhone con **PGPony**: importa `hc_universal_pgp_public.asc`, selecciona `SHA384SUMS.txt` y su firma `.sig`/`.asc` → Compartir → PGPony → confirma **Valid** con huella `7D7AA49BF49E6772640E6805B34A238E1948A05E`.)*
3. **Verificación en vivo:** abre **Auditoría Cripto** en `https://127.0.0.1:8443` (`/api/v1/security/integrity`) y confirma `ok: true`, `crypto_rsa_free: true`, `pgp_intrinsic_seal_verified: true` y Key ID `B34A238E1948A05E`.

### Sello Intrínseco de Autoría PGP (`v9.0`)
- **PGP Key ID:** `B34A238E1948A05E` · **Fingerprint:** `7D7AA49BF49E6772640E6805B34A238E1948A05E`
- **Sello Intrínseco HMAC-SHA384 (`OFFICIAL_AUTHOR_INTRINSIC_SEAL_SHA384`):** `600c220d2e4f596bf896c34bbd32b7a0bccff29b6a92933bb2a2f7e1051c13e5e7f6db34e36b416ed4e4a4d8c972d0ee`

### Tabla de Integridad — SHA-256 y SHA-384 por Archivo

| Archivo | SHA-256 | SHA-384 (prefijo) |
| --- | --- | --- |
| `HC_Universal_Windows.bat` | `8b6ab59fedc88dc0021aa5eab005eab5a8749d8c2071af52f8d2f05b06543453` | `017639523908a8fedb8fd63c43e1d13c...` |
| `HC_Universal_Linux.sh` | `f88ba106634e114a796d02501cba2ae4c347c1047413e74e9def91847a17d8f8` | `dc69aaa1597bbffd49cd4c7a7c9ba4fb...` |
| `HC_Universal_Mac.command` | `f88ba106634e114a796d02501cba2ae4c347c1047413e74e9def91847a17d8f8` | `dc69aaa1597bbffd49cd4c7a7c9ba4fb...` |
| `Iniciar_HC_Universal_Linux.desktop` | `1920649bf87ce0f40b0c3cc6b59f816e78791894eca9f31863988d2342aee4ef` | `691a6a1d35500e591a22ea2a1f9cacff...` |
| `Actualizar_HC_Universal_Windows.bat` | `693fb3383dd0267c782e3fd678fec4bf5ad16cdde7fb9d48b039f3c9ac48b21a` | `fd1c373e2d233f2fd6aadd41fc077f84...` |
| `Actualizar_HC_Universal_Linux.sh` | `83367391494708555d48d8d9242140fae3b8b25758c6d3a334a2302487edb8e2` | `cdfc8a9836749ded7e8d0461e3f79c5a...` |
| `Actualizar_HC_Universal_Mac.command` | `83367391494708555d48d8d9242140fae3b8b25758c6d3a334a2302487edb8e2` | `cdfc8a9836749ded7e8d0461e3f79c5a...` |
| `certificados_tls_v9.0.zip` | `ce44da4c1acfe023d60e50fe9b0e151ce7146a92d33aac36623ca9ae5861b71d` | `363898c19569f1fec0664a8e81eb7ced...` |
| `extension_puente_v9.0.zip` | `c630ddcd2ee3d4c13b50910a042cfc9ee0653d3ac7809e30688fc129564f5b20` | `dd0f3bafcb46ca8d27cc2a8985ca8699...` |
| `extension_puente_firefox_v9.0.zip` | `43bfe678b2ab1eaa51d4820e2d55e3bf88c83fb967b8e3dc7b71e828087d2578` | `e5c22dd4a4d45b5f02b4f5b59931008e...` |
| `PROMPT_ASISTENTE_MEDICO_v9.0.md` | `ef1eef09e83b0116e8b1559a904fc234576928df42c4b716d9d9875c29125938` | `8d5f2a446a7bc2d10e7c1b8fc05a9c5c...` |
| `META_PROMPT_ACTUALIZAR_SKILL_v9.0.md` | `4930b44e88c741a23ffaff64ca414bc60202d52b75f7fbe9cbf66f32a0543189` | `4d7b327d3ed7256c0f8e1d230b805c32...` |
| `CHANGELOG.md` | `af4dd96336a6953d0bdd67d4ecd3c85a6e1fb4fb7314d0ffd64854b327bdd192` | `4e9f8d1003e0da3da5cb5d31af0662df...` |
| `.gitignore` | `c70732cecfe51a03fcd69a9f4fc64becaf45343a3a2c0700c1db4be3eef7a65d` | `ed3ac773a6cce55efa8d35b6052bb3c0...` |
| `LICENSE` | `119bf61c3e7370f11f5b736ab7356485c27c8e18d5739e938b74b237c3a75829` | `a8c370bdd454826951437bb8549689cd...` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` | `34dd1411575c4e960fe89c69531da200...` |
| `GITHUB_PUBLICACION_v9.0.md` | `5e7b94deec5443301e635a0cd0628497649b0e2461e99e5a0586a0f3b560a4c7` | `3920364f67dbf28480750a31837b10b1...` |

### Clave Pública PGP Oficial (Ed25519 / Cv25519 — 0% RSA)
- **Identidad:** `Npublic57 <h.pout003@passmail.com>`
- **Key ID:** `B34A238E1948A05E` · **Fingerprint:** `7D7AA49BF49E6772640E6805B34A238E1948A05E`
- **SHA-256 de `hc_universal_pgp_public.asc`:** `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4`

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----
Comment: PGPony - PGPony.app

xjMEaxc+JRYJKwYBBAHaRw8BAQdA2AmbUCqbqVljQW+42JpLFaMBAc/QUWhX8HqquIkD
ZSHNIk5wdWJsaWM1NyA8aC5wb3V0MDAzQHBhc3NtYWlsLmNvbT7CfAQTFggAJAUCaxc+
JQIbAwIZAQQLCQgHBBUKCQgEFgIDAQIeAQUJA8MPwAAKCRCzSiOOGUigXqtwAQC52rr8
lQbRzmJDVZH1fGGomIwoKzbBYjhg/4BX0Kz2oQD/db2xHmxA2/hRyNy5l7AEu1NWvuSg
sUhLm97YOPJlgALOOARrFz4lEgorBgEEAZdVAQUBAQdAgnuA26K+tceO8UXzm8Sr7eZn
zI5mFCPF3gb0TaM7ZF8DAQgHwmEEGBYIAAkFAmsXPiUCGwwACgkQs0ojjhlIoF7QtwD/
cFSkmxQUxM2l64m5zkKJDx75pd7Hn9+OpTFWdeFh5XsBAOUjIIp90sSzwwCUv19LEg6C5
ghBZ/wAe0kGMe0kmWoD
=wsGE
-----END PGP PUBLIC KEY BLOCK-----
```
