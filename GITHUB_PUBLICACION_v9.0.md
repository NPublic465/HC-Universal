# Kit Minucioso de Publicación en GitHub — HC Universal v9.0

Guía exacta de copiar y pegar en cada pantalla de GitHub para publicar **HC Universal v9.0** limpio, sin rastros de versiones previas, con puerta de calidad automática (`.github/workflows/ci.yml`), `.gitattributes` y verificación criptográfica 100% consistente.

## 1. Sección "About" (barra derecha del repositorio → ícono de engranaje)
- **Description (copia y pega):**
  `Suite clínica UCI 100% local (HTTPS TLS 1.3 · 0% RSA · Bóveda Argon2id+AES-256-GCM · .hcvault Delta · PGP Ed25519) con autocaptura multi-archivo en carpetas (Dia/Noche), Nota Médica Adicional multi-nota, privacidad híbrida Habeas Data/HIPAA, Pre-Aval/Checklist, SBAR, Swan-Ganz, VIS y MBE.`
- **Topics (etiquetas):**
  `uci icu medical privacy habeas-data hipaa tls13 ecdsa-p384 argon2id aes-gcm ed25519 sbar swan-ganz pharmacovigilance offline-first`

## 2. Archivos a Subir / Reemplazar en la Rama `main` del Repositorio
1. Elimina cualquier archivo con versión antigua (`v4.*` / `v5.*` / `v6.*`) que haya quedado en la raíz del repositorio.
2. Sube desde `HC_Universal_v9.0_carpeta/`:
   - `README.md` (portada principal — ya incluye el Sello Intrínseco y hashes exactos de v9.0)
   - `CHANGELOG.md` (historial completo e ininterrumpido `v0.0 → v9.0`)
   - `LICENSE` (MIT 2026 + aviso clínico-regulatorio y médico-legal v9.0)
   - `.gitignore` y `.gitattributes` (blindaje anti-PHI + preservación exacta CRLF/LF para hashes)
   - `hc_universal_pgp_public.asc`
   - `PROMPT_ASISTENTE_MEDICO_v9.0.md` y `META_PROMPT_ACTUALIZAR_SKILL_v9.0.md`
   - `GITHUB_PUBLICACION_v9.0.md`
   - `.github/workflows/ci.yml` (guardia anti-PHI + `py_compile` + `bash -n` + `test_suite_v9_0.py` 334/334 PASS + sumarios)
   - *(Opcionales para código abierto auditable y CI completo en `main`):* `hc_server_v9_0.py`, `build_hc_universal_v9_0.py`, `test_suite_v9_0.py`
3. **Commit message:** `Release HC Universal v9.0 (Autocaptura Multi-Archivo Dia/Noche · Nota Médica Adicional Multi-Nota · Editor Tri-Target · 334/334 PASS)`

## 3. Mensaje de Bienvenida (GitHub Discussions → Announcements → Pin)
- **Título:** `¡Bienvenido a HC Universal v9.0!`
- **Cuerpo:**
```markdown
# ¡Bienvenido a HC Universal v9.0!

**HC Universal v9.0** consolida historias clínicas extensas de UCI (500+ páginas, laboratorios, cultivos, imágenes, balances, Swan-Ganz y VIS) con **anonimización híbrida 100% local (3 capas)** y **Bóveda Cifrada Total (`Argon2id + AES-256-GCM` + respaldos incrementales `.hcvault` delta, 0% RSA)** para que el médico mantenga control clínico y privacidad absolutos.

- **Instalación para todos (0 permisos de administrador / 0 `sudo`):** descarga `HC_Universal_v9.0_Publico.zip` en **Releases** y sigue la guía paso a paso "Para Dummies" en `README.md`.
- **Entrega de Turno SBAR (individual y multi-paciente):** lista para copiar y pegar en Excel, LibreOffice o LibreWolf sin logo de clínica ni nombre de médico.
- **Autenticidad verificable:** clave pública PGP Ed25519 (`B34A238E1948A05E`) y sello intrínseco HMAC-SHA384 incrustados en el código.

¿Sugerencias clínicas o formatos nuevos de historia? Abre un *Issue* (**siempre sin datos reales de pacientes ni carpetas `hc_datos/` o `casos/`**).
```

## 4. Configuración del Release en GitHub (`Releases` → `Draft a new release`)
- **Tag:** `v9.0` (*Create new tag: v9.0 on publish*)
- **Target:** `main`
- **Release title:** `HC Universal v9.0 — Suite Clínica UCI Cifrada (Privacidad Híbrida · Argon2id + AES-256-GCM · .hcvault Delta · TLS 1.3 · 0% RSA · Win/Linux/macOS)`
- **Marcar:** `Set as the latest release`

### Texto para pegar en "Describe this release"
```markdown
## HC Universal v9.0 — Release Mayor Modular Certificado 360° (334/334 Pruebas Forenses PASS)

**HC Universal v9.0** consolida la arquitectura modular (`hc_universal_src/` -> monolito portable), inteligencia clínica longitudinal 100% offline, entrega institucional ISBAR `.xlsx` nativa fiel a formato hospitalario UCI, Tablero Global de Ronda en vivo y verificación criptográfica asimétrica Ed25519 (0% RSA · TLS 1.3 · Argon2id + AES-256-GCM · 0 permisos de administrador ni `sudo`).

### Novedades Principales de v9.0 (Los 5 Horizontes)
- **Horizonte 2 — Arquitectura Modular Reproducible (`hc_universal_src/` → Monolito Portable):** 13 módulos Python limpios (`01_core_security.py` a `12_watcher_and_api.py`) ensamblados bit a bit por `build_hc_universal_v9_0.py` en `hc_server_v9_0.py`, 4 lanzadores autocontenidos y 3 actualizadores In-Place (0% PowerShell Bypass, 0 root/sudo).
- **Horizonte 3 — Inteligencia Clínica Longitudinal 100% Offline (`POST /api/v1/clinical/longitudinal`):** motor determinístico **SOFA y ΔSOFA** en 6 dominios con alerta **Sepsis-3 (`ΔSOFA >= +2`)**, alerta de **Velocidad de Corrección de Sodio (`ΔNa+ > 8` ALTO / `> 10` CRÍTICO riesgo desmielinización osmótica)**, **Contador Exacto de Días de Antibiótico Activo (PROA `>= 7 días` sin inventar fechas)**, comparador **Ayer vs. Hoy** (10 laboratorios + cultivos/imágenes) y **gráficos de tendencia SVG 100% offline** (VIS, Lactato, PaFi, Creatinina, Sodio, Balance) conectados al Panel Verde.
- **Horizonte 4 — Entrega Institucional ISBAR `.xlsx` Nativo + Tablero Global de Ronda (`POST /api/v1/ai/isbar-all`, `POST /api/v1/ai/isbar-xlsx/export`, `GET /api/v1/ronda/tablero-global`):** exportación `.xlsx` fiel al formato hospitalario UCI (`DD mmm`, `C1:F1` `FORMATO DE ENTREGA DE TURNO UCI`, Fila 2 Servicio/Médico local/Fecha, Fila 3 congelada `A4` con 6 columnas `Cama | I – Identificación | S – Situación | B – Información | A – Evaluación | R – Recomendaciones`, comentario en `B3`, anti-Formula Injection y Candado Habeas Data `HTTP 422`), editor inline de 6 columnas, anexado de pestaña diaria a libro `.xlsx` histórico existente, fallback OOXML en Python puro (0 dependencias) y **Tablero Global de Ronda** con semáforo de gravedad por cama en vivo.
- **Horizonte 5 — Verificación Asimétrica Real Ed25519 (0% RSA) + CSP3 Nonce (`GET /api/v1/security/ed25519-verify`, `POST /api/v1/security/verify-signature`):** extracción real de la clave pública Ed25519 de 32 bytes desde el bloque OpenPGP `B34A238E1948A05E`, validación real `Ed25519PublicKey.verify()` e inyección de nonce criptográfico CSP3 único por petición en `GET /`, manteniendo Sello Intrínseco HMAC-SHA384 `600c220d2e4f596bf896c34bbd32b7a0bccff29b6a92933bb2a2f7e1051c13e5e7f6db34e36b416ed4e4a4d8c972d0ee`.
- **Horizonte 1 + Base Endurecida v7.7:** 0 emojis/dingbats en UI, 100% botones/selects con tooltip, extensiones Chromium/Firefox con paridad 7/7 y `new URL()` estricto, bóveda fail-closed con bloqueo `HTTP 423`, `requirements.txt`, `.gitattributes` y CI Forense verde (334/334 PASS).

### Inicio Rápido "Para Dummies" (3 pasos)
1. Descarga **`HC_Universal_v9.0_Publico.zip`** y descomprímelo.
2. Ejecuta tu lanzador: **Windows** (`HC_Universal_Windows.bat`), **Linux** (`Iniciar_HC_Universal_Linux.desktop` o `./HC_Universal_Linux.sh`) o **macOS** (clic derecho → Abrir en `HC_Universal_Mac.command`).
3. En `https://127.0.0.1:8443`, pulsa **Instalar / Verificar Certificado**, elige tu modo de Bóveda y carga `extension_puente_v9.0.zip` (o `extension_puente_firefox_v9.0.zip`).

### Verificación de Integridad (SHA-256) — Artefactos `v9.0`

| Archivo | SHA-256 |
| --- | --- |
| `HC_Universal_Windows.bat` | `8b6ab59fedc88dc0021aa5eab005eab5a8749d8c2071af52f8d2f05b06543453` |
| `HC_Universal_Linux.sh` | `f88ba106634e114a796d02501cba2ae4c347c1047413e74e9def91847a17d8f8` |
| `HC_Universal_Mac.command` | `f88ba106634e114a796d02501cba2ae4c347c1047413e74e9def91847a17d8f8` |
| `Iniciar_HC_Universal_Linux.desktop` | `1920649bf87ce0f40b0c3cc6b59f816e78791894eca9f31863988d2342aee4ef` |
| `Actualizar_HC_Universal_Windows.bat` | `693fb3383dd0267c782e3fd678fec4bf5ad16cdde7fb9d48b039f3c9ac48b21a` |
| `Actualizar_HC_Universal_Linux.sh` | `83367391494708555d48d8d9242140fae3b8b25758c6d3a334a2302487edb8e2` |
| `Actualizar_HC_Universal_Mac.command` | `83367391494708555d48d8d9242140fae3b8b25758c6d3a334a2302487edb8e2` |
| `certificados_tls_v9.0.zip` | `ce44da4c1acfe023d60e50fe9b0e151ce7146a92d33aac36623ca9ae5861b71d` |
| `extension_puente_v9.0.zip` | `c630ddcd2ee3d4c13b50910a042cfc9ee0653d3ac7809e30688fc129564f5b20` |
| `extension_puente_firefox_v9.0.zip` | `43bfe678b2ab1eaa51d4820e2d55e3bf88c83fb967b8e3dc7b71e828087d2578` |
| `PROMPT_ASISTENTE_MEDICO_v9.0.md` | `ef1eef09e83b0116e8b1559a904fc234576928df42c4b716d9d9875c29125938` |
| `META_PROMPT_ACTUALIZAR_SKILL_v9.0.md` | `4930b44e88c741a23ffaff64ca414bc60202d52b75f7fbe9cbf66f32a0543189` |
| `CHANGELOG.md` | `af4dd96336a6953d0bdd67d4ecd3c85a6e1fb4fb7314d0ffd64854b327bdd192` |
| `.gitignore` | `c70732cecfe51a03fcd69a9f4fc64becaf45343a3a2c0700c1db4be3eef7a65d` |
| `LICENSE` | `119bf61c3e7370f11f5b736ab7356485c27c8e18d5739e938b74b237c3a75829` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` |
| `hc_server_v9_0.py` | `37514335709eedba4d984771de3b754d5747688368ef801f5882cf303bd279fd` |
| `build_hc_universal_v9_0.py` | `7f23d6c0c421fd143599fa1fd5c070a4430f229b1912ce1815c6fb9273abba98` |
| `test_suite_v9_0.py` | `49d7b40d73f7fc87f4a2876af0b4f80fa3b25166a828ee22ad794337f15bb8d5` |
| `.github/workflows/ci.yml` | `df0375839ba6f507b115d01575899c7fd22fd44de2492a493d6e4383705a39d2` |
| `.gitattributes` | `1b57cb6c8684493c04165bac5ba3f2a3f978c834e9e60b41965a21db76ba9195` |
| `requirements.txt` | `4e5c72e570150ece58ddf15f88056dbd8042d20b94593190a5d558a65fc0edf5` |
| `00_REGLAS_EN_TITANIO_IA.md` | `fabf07778917d48cd346c984b1d2ae5e9c191c4a2d15be678a562f24b4157763` |
| `GEMINI.md` | `7ca59d830e7a9fc6eaf2ef4923bfb6a4506d1bd5b3f7353a04976f864458ef5d` |
| `CLAUDE.md` | `9ed079d637388b4a3916144d3432972d941a6bd377fab78c1d02b456b67cf341` |
| `AGENTS.md` | `c81393bffb501643cdd60a9af25f76b8e4c26c7380f9b0483811b4595dc014d9` |
| `.geminiignore` | `a783968a0d9ac991aa4c04cfc0ecd898ebde2fe5b3bbd35f85a2eefacc3fd887` |
| `.claudeignore` | `dd0c2622564022c37b653ef45a7ef1674ccd20544252954da41b427875fd8aa9` |
| `.claude/settings.json` | `10339f5399043eb1e9fb6d255e7326d7a9c99fdf03c65b6c02cf360dca27e9cf` |
| `ANTIGRAVITY_WORKFLOW.md` | `4613912e1c38611a056f3bf32f51591e082326aa2e96b1995b5268d44806949e` |
| `hc_universal_src/00_INDICE_MODULOS.md` | `d1001cfb5d1ea722be2b560c859e73a1652f1212a7753c1ff4b2cd8160d5adcf` |
| `hc_universal_src/hc_v90_mod_p001.py` | `f17eddb9312dd7b942a800d791684bfc61de1aae25d07ba7d4b71a8d0b0a45dd` |
| `hc_universal_src/hc_v90_mod_p002.py` | `97dcec45036e1947a6e21815231faf11a007519023684b1fe422d532f603a104` |
| `hc_universal_src/hc_v90_mod_p003.py` | `a364ff61ce7a24ccb81f4b058ed61827ccd2049419098e8a622a41fd264ef50e` |
| `hc_universal_src/hc_v90_mod_p004.py` | `7bf4de506a47747c31d268032a59c4decc4d380d04cf7ffd3c99c9047b7e4b48` |
| `hc_universal_src/hc_v90_mod_p005.py` | `1f866b296854d9426492094ce07999b2dfb5d1c33e2ba23899ed529e6fc440dc` |
| `hc_universal_src/hc_v90_mod_p006.py` | `ae47982916bb7d1401ec21364532f14c4ebb730bad98a3e346167328296a3863` |
| `hc_universal_src/hc_v90_mod_p007.py` | `1b85f3c1da5775a062063ed9e61ebaaa9f7b66716f65ca5c2c92f2efd83fc483` |
| `hc_universal_src/hc_v90_mod_p008.py` | `377bb62e76981010c82041a383381a0f309e8b07ae401c5a9ac63876b45a7384` |
| `hc_universal_src/hc_v90_mod_p009.py` | `e9c067e88af48a7a4a76264278ebc0586a9d0c872f37f249dc6c943adf3a9e2d` |
| `hc_universal_src/hc_v90_mod_p010.py` | `cce5d40dc9fb944007ed5e9c87753647abfc3d55ee49ae566c5a3e970b12f7e0` |
| `hc_universal_src/hc_v90_mod_p011.py` | `1427e67d6b2e1969240bf753f2f3adb4c401ca2ad2744042769ed0d36a834711` |
| `hc_universal_src/hc_v90_mod_p012.py` | `0c36dcf8ac831a05ff6e3832afe4de83b9f850d2deaa71a499bca73049b97150` |
| `hc_universal_src/hc_v90_mod_p013.py` | `0bccb0d1170281f4f4f68e368c76d6492127e339c295c29e937e246ca79b351e` |
| `hc_universal_src/hc_v90_mod_p014.py` | `9337f060b9b015b27cc4058fd38b50fac762f1da62db3d2eb94e50b43090f68c` |
| `hc_universal_src/hc_v90_mod_p015.py` | `4abbd2da0bf52c93f77dbf52e59612518c9e9594ad09b6c90705813045a8782e` |
| `hc_universal_src/hc_v90_mod_p016.py` | `ac48253482621256585b6d3dd8792dd46b2486a48d6cc4ee042563cb3b5a5f83` |
| `hc_universal_src/hc_v90_mod_p017.py` | `d007a11994fe4d029798c5ddb92698d9c93fb4cd1590f8be6d14a4c76e70c987` |
| `hc_universal_src/hc_v90_mod_p018.py` | `c326f1bbe0cae3055542b711c0df410a7756dd7b205e3e641d48592f9fdfaa03` |
| `hc_universal_src/hc_v90_mod_p019.py` | `0878aeac7fabce323c2907dd5b5a74ed63625c086ff8b5700bfbf28832d55342` |
| `hc_universal_src/hc_v90_mod_p020.py` | `1c764123fea574ac047a7f1fdcb235bb9aaf2da20448db9db244c8d2f96eba0e` |
| `hc_universal_src/hc_v90_mod_p021.py` | `1541c6dc7d61da9b58969cdbefb297ab7175ef7b3455892fad96962ce3dd43c1` |
| `hc_universal_src/hc_v90_mod_p022.py` | `8a089497de48d18f95c210bffeb8f9d03701dee9f3240f14ea9a88e801b96993` |
| `hc_universal_src/hc_v90_mod_p023.py` | `e9e6a4105ad649c9cd0f2ceccdb25a60d0fedffebc2867b456e8a8281b52e204` |
| `hc_universal_src/hc_v90_mod_p024.py` | `99fdbbd4dded27c3f6abb984a3c8f378ad8cdba543fb54dad182b2688dfb14f9` |
| `hc_universal_src/hc_v90_mod_p025.py` | `6455c82c49061cea6f076d99420d20cf475260327d1c56620d1c9e9e20b8dc70` |
| `hc_universal_src/hc_v90_mod_p026.py` | `2f25b3b8da21df5fdacd1c95357b60f95d8321f8804bf632c3f413249c9358ed` |
| `hc_universal_src/hc_v90_mod_p027.py` | `927e06f6bf5745f641ddef542bf8a582984f9f8c044d61a045c7efb3e84cf9d4` |
| `hc_universal_src/hc_v90_mod_p028.py` | `76335cf2bcc79240518b77a42190b0ad750357abbd293bc9a270a5b8b0c9001d` |
| `hc_universal_src/hc_v90_mod_p029.py` | `a27d9eca84e1810a623bb42055b08771abb3a35c690664ee53a88e7a38bd3d2f` |
| `hc_universal_src/hc_v90_mod_p030.py` | `e1493cc8bfee3de91a5d17b239d7fb1c0c701ca787a5a386fff76e63e30f56f9` |
| `hc_universal_src/hc_v90_mod_p031.py` | `50e6934e68419276f42b3c8cc476fabcc5768805b8f4f9e52eb1b0abd6a39784` |
| `hc_universal_src/hc_v90_mod_p032.py` | `87d86b5b96f7d71402e3857b516ce19822becb76a95855ef254fe045a9b5f90f` |
| `hc_universal_src/hc_v90_mod_p033.py` | `ce5ec555524965f9f9dab4abebddbe786895c6c213167884238c093db1122fba` |
| `hc_universal_src/hc_v90_mod_p034.py` | `75f787baf9acf77a73267c1ed0fb6f99bd8f5c91f27321fe8152cd5569c8a286` |
| `hc_universal_src/hc_v90_mod_p035.py` | `11a94f0b2532c4d8b25c54aa059c078af40abf5e247983b7e57b361b58f6e715` |
| `hc_universal_src/hc_v90_mod_p036.py` | `cd0a2f0b05b750773a41ad8d0b8e71ce2148dba77c2a97aa3db8a7edb3b61fab` |
| `hc_universal_src/hc_v90_mod_p037.py` | `80815859d60785e5a3d15ff53426b2f4f4aebfbac26908236e012f364d17285c` |
| `hc_universal_src/hc_v90_mod_p038.py` | `fad56bf5bc4901af19237135fc6d85a8308c7262d404aa1eaed0287c5105ef60` |
| `hc_universal_src/hc_v90_mod_p039.py` | `c2c7dc01c485316db394a507d73219af50c433813daad3bc2989733f9e7d68d8` |
| `hc_universal_src/hc_v90_mod_p040.py` | `a5c3f5277aeffd2522fb16f9c404b50c6c24cc02ca9188e4fbda0d647545b4db` |
| `hc_universal_src/hc_v90_mod_p041.py` | `55bd0b646b84829fee597ae770a02b30323a36dc8c4c441761115771f789114f` |
| `hc_universal_src/hc_v90_mod_p042.py` | `406be93b852acf7f835ffcd87dc3af3bf1b1669060b36520913b28cfc7067da5` |
| `hc_universal_src/hc_v90_mod_p043.py` | `5ab9f72d1077a69d01d51c3de37b7127f5acb48a5d861d56ea9354fe79ec4343` |
| `hc_universal_src/hc_v90_mod_p044.py` | `06b6e826058fdd734466b0d61540e0318cf2eba7dd29a8afe0d17244f16f2706` |
| `hc_universal_src/hc_v90_mod_p045.py` | `052bb2d87255431a86efee41e0db44bd3783be69cea13ea4910e1c23acbf0924` |
| `hc_universal_src/hc_v90_mod_p046.py` | `c751e132da87bb5a5445b48b4976c098c3097ca250c0a4ab624b63bafe44fb0f` |
| `hc_universal_src/hc_v90_mod_p047.py` | `0db40471f6afb73eeca11fb2fcf5436349c8f004cb96878738db47e7fda6591e` |
| `hc_universal_src/hc_v90_mod_p048.py` | `bcea358c40784560891953a9e8609cdce02bf0487193b0853f8b1742c5bb8d9e` |
| `hc_universal_src/hc_v90_mod_p049.py` | `86d2daabc17ebc82e493d655d4ec24998f8b3af04e56f61ed90866413918273f` |
| `hc_universal_src/hc_v90_mod_p050.py` | `5c12b5991e4cfec90f0c03515b2f16d4874192fa565764430f34f761ed5227e4` |
| `hc_universal_src/hc_v90_mod_p051.py` | `16daf0e436890102d9e55d51f06bcae99608905b41464e6e65f38e7422ed84c2` |
| `hc_universal_src/hc_v90_mod_p052.py` | `6777702c104b7f248aa3a2f78444307d8c093259d9c04ebac5fb0c0d0c4088f4` |
| `hc_universal_src/hc_v90_mod_p053.py` | `385f1ed31547596f1d25917e4ab69714cbdb55ff8d33745366cb88c494ff6f5e` |
| `hc_universal_src/hc_v90_mod_p054.py` | `923082a920a41de07c61f39b4cdb93454507f9ec54dd4848b62e8c00fe56c5f1` |
| `hc_universal_src/hc_v90_mod_p055.py` | `f466b8286a06091970b669e069a77b2e553a073a85d6aeffab8047aa41042533` |
| `hc_universal_src/hc_v90_mod_p056.py` | `745405deb49f1e1957b0caa8f280de96d0f5481349a5f116c9e1defb8fb6259d` |
| `hc_universal_src/hc_v90_mod_p057.py` | `14a6a53436f99dc3d9851f68940526d320fcb94478bc9cef1d354d9c6be9161f` |
| `hc_universal_src/hc_v90_mod_p058.py` | `a311478dbf0d842a8ca1756628cd36aeaccb76d564d39d5edf2fa261d99d657e` |
| `hc_universal_src/hc_v90_mod_p059.py` | `1b8d19d14df53c1a469dbaba103377dc01dfed7894a7b2761dcae65769c48333` |
| `hc_universal_src/hc_v90_mod_p060.py` | `463d59fae83a2df8a79d8c4bbf4dc2b699a654f695e5fd5b5ba36e955a6c5e36` |
| `hc_universal_src/hc_v90_mod_p061.py` | `963356f83d279431b1d5b3421f1b7e5ca1eaf798d0ac26d11821edc138256866` |
| `hc_universal_src/hc_v90_mod_p062.py` | `01be8d72df0955e1c84c483effcdfe2364cfddc1454fa55cfc0bbc2d70d32c2e` |
| `hc_universal_src/hc_v90_mod_p063.py` | `85e937cca2d5f72d5c8498ee16d9c5ab10c98ae2681467b0a55744344c5eb412` |
| `hc_universal_src/hc_v90_mod_p064.py` | `d4a91e53d73c1de250c2f3a9e50d48c54881e8192be2268b10c3b8dee22234bc` |
| `hc_universal_src/hc_v90_mod_p065.py` | `a76b48a41bf6ee48df4620c5bdb496a45fc4a0b757bf363cd38a8fe06e48ff0c` |
| `hc_universal_src/hc_v90_mod_p066.py` | `57a4aedb1c5fb592ebf67b2e3fffce9481453ca3aa6ff8b56d8e07699cb3f614` |
| `hc_universal_src/hc_v90_mod_p067.py` | `6a83bfa2a5ac33ec5f65541a5ffb1ec0b479040cf2b91470466d751fdbc07f17` |
| `hc_universal_src/hc_v90_mod_p068.py` | `cef1ea844d334f3baae988e30f83ce360516a557bba54521d17dc2a5b9d28277` |
| `hc_universal_src/hc_v90_mod_p069.py` | `34cf0d4da6e0b071bf104b00f68a8563dc000580635c56a2e5dc1f1955e25b54` |
| `hc_universal_src/hc_v90_mod_p070.py` | `4c27672e95f51d7d9cacd41191df05509c64ae2949a1ed85e709f0000d0466e3` |
| `hc_universal_src/hc_v90_mod_p071.py` | `169adec6825720d4bcab40a76c5833f48faa8563e84c4c2be93e218f1180c01f` |
| `hc_universal_src/hc_v90_mod_p072.py` | `24f75d37b30fb69dff9422226429523ddfa15e341307d8dcf0d58d51d1df2ddf` |
| `hc_universal_src/hc_v90_mod_p073.py` | `4ce2893aed8708441381313544510027e5f17b6eb7affdcc7895e7873fb16f65` |
| `hc_universal_src/hc_v90_mod_p074.py` | `93482277a860391630791dfe30e6765dfe077f1b78b3d3f8a1cb9978ab870304` |
| `hc_universal_src/hc_v90_mod_p075.py` | `d6ffb774ca251bfad199b2208d2fe2c9fa1be1dfe65b9ea758497bbd5ba7d3fd` |
| `hc_universal_src/hc_v90_mod_p076.py` | `0c86706b7b3e4c3a44cd0bf8fa581b4f4d4597d178389b21669a2c917439fe95` |
| `hc_universal_src/hc_v90_mod_p077.py` | `91cece537ff685dd054824fce4802fa54035c81d4e5f085e1ae8e35ab887d338` |
| `hc_universal_src/hc_v90_mod_p078.py` | `cf807c393c5ed33415d689f9792fbc342fca1759df3a646fe2a9721cf7c8fd22` |
| `hc_universal_src/hc_v90_mod_p079.py` | `22c0d6451735d098175a8996c02e9a20e2f1a7f0272e3fe2f0073bcbf3e48ba5` |
| `hc_universal_src/hc_v90_mod_p080.py` | `e41936a4f9f190a544b862a4718f433424c59e35b2d396c31eda90f7cdec3c5e` |
| `hc_universal_src/hc_v90_mod_p081.py` | `79fd3a290b26d3abbcd0a412d5e72bc9641ca0f2facc34a226e8a59ed89aa14e` |
| `hc_universal_src/hc_v90_mod_p082.py` | `271195be8a93f48d7e0149400ab078e8f499180bcf9677ef625e708db73de2b5` |
| `hc_universal_src/hc_v90_mod_p083.py` | `db1cd3c786e95b8f865f4a0f4bcd402775dc35a8824e42b43a06c78e38c75e8b` |
| `hc_universal_src/hc_v90_mod_p084.py` | `3fc771304536149254bc7835f72080ae3825281724e4447f654f845ede6e277f` |
| `hc_universal_src/hc_v90_mod_p085.py` | `c43b98538d3586aef7148b5717da49c71a33e1791f1b9a6071a3d6a5be7c0f77` |
| `hc_universal_src/hc_v90_mod_p086.py` | `1afaa6e4fa0e4601c86f6a73d24834974a899e532d2c033f74248b3aa54664da` |
| `hc_universal_src/hc_v90_mod_p087.py` | `693f21c54a925362da26a8843e1e1de64a976d03be46cc6313a0c083a69790cb` |
| `hc_universal_src/hc_v90_mod_p088.py` | `7776dbe36e4076052fca4b83ca97637fba795a6427d9badf7a982c04833daa8b` |

> Los hashes de los tres paquetes `.zip` (`Actualizador`, `Publico` y `Completa`) (`HC_Universal_v9.0_Publico.zip` y `HC_Universal_v9.0_Completa.zip`) se entregan en `RELEASE_v9.0_SUMARIOS.txt` (archivo externo a los `.zip` para evitar circularidad criptográfica). Verifica todos los archivos descomprimidos de una sola vez con `SHA256SUMS.txt`, `SHA384SUMS.txt` y sus firmas `.asc`/`.sig` generadas con la llave Ed25519 `7D7AA49BF49E6772640E6805B34A238E1948A05E`.
```

## 5. Compilación y Empaquetado Reproducible en 1 Comando (Futuras Versiones)
Desde `HC_Universal_v9.0_carpeta/`:
```bash
python3 build_hc_universal_v9_0.py --package
```
Regenera y sincroniza al 100% los 4 lanzadores y 3 actualizadores In-Place, `.github/workflows/ci.yml`, `.gitattributes`, `GITHUB_PUBLICACION_v9.0.md`, ambos `README.md`, `SHA256SUMS.txt`, `SHA384SUMS.txt`, `HC_Universal_v9.0_Publico.zip`, `HC_Universal_v9.0_Completa.zip` y `RELEASE_v9.0_SUMARIOS.txt`.

## 6. Firma Criptográfica Final (PGPony en iPhone o `gpg` en PC) Antes de Publicar
1. Descomprime `HC_Universal_v9.0_Publico.zip` y verifica `sha256sum -c SHA256SUMS.txt && sha384sum -c SHA384SUMS.txt`.
2. Firma **fuera** de los `.zip` `SHA256SUMS.txt`, `SHA384SUMS.txt` y `RELEASE_v9.0_SUMARIOS.txt` con tu clave privada Ed25519 `Npublic57 (B34A238E1948A05E)` usando **PGPony** o `gpg --detach-sign --armor`.
3. Adjunta `HC_Universal_v9.0_Publico.zip`, `HC_Universal_v9.0_Completa.zip`, `SHA256SUMS.txt`, `SHA384SUMS.txt`, `RELEASE_v9.0_SUMARIOS.txt`, sus firmas `.sig`/`.asc` y `hc_universal_pgp_public.asc` en **Attach binaries** del Release `v9.0` en GitHub.
