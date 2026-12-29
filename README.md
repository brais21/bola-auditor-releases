<p align="center">
  <img src="assets/logo.png" alt="Logo de BOLA-Auditor" width="96" />
</p>

<h1 align="center">BOLA-Auditor Desktop</h1>

<p align="center">
  <strong>Auditoría automatizada y Local-First de control de acceso (BOLA/IDOR y BFLA en la beta Free; GraphQL y BOPLA en Pro/GA).</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/release-v2.0.0--rc1%20Beta-0ea5e9" alt="Release v2.0.0-rc1 Beta" />
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-334155" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/architecture-Local--First-10b981" alt="Local-First" />
  <img src="https://img.shields.io/badge/benchmark-0%20FP%20%7C%20Precision%201.0000-16a34a" alt="0 FP Benchmark" />
</p>

> **English summary:** BOLA-Auditor Desktop is a Local-First Windows x64 application for pentesters and AppSec teams that automates differential authorization testing (OWASP API1:2023 BOLA/IDOR, API5:2023 BFLA, API3:2023 BOPLA). Raw captures, session tokens, and SQLite databases stay on your machine; only PII-scrubbed structural digests reach your chosen BYOK LLM provider (Google Gemini, OpenAI, or Anthropic). The `v2.0.0-rc1` public beta is free with BYOK.

---

## Por qué BOLA-Auditor

Los escáneres DAST tradicionales buscan firmas sintácticas (XSS, SQLi, cabeceras ausentes), pero **no comprenden las relaciones de propiedad ni las fronteras entre roles**. Por eso pasan por alto vulnerabilidades críticas de control de acceso:

- **BOLA / IDOR (OWASP API1:2023):** `user_b` accede o modifica recursos de `user_a` cambiando un identificador.
- **BFLA (OWASP API5:2023):** un usuario estándar ejecuta funciones reservadas a administradores.
- **BOPLA / Mass Assignment (OWASP API3:2023):** exposición o escritura indebida de propiedades sensibles.

### Motor híbrido en 3 capas

1. **Verificador diferencial determinista:** compara respuestas entre el actor propietario (*baseline*) y el actor de menor privilegio (*probe*) evaluando códigos HTTP, similitud estructural y diferencias recursivas con `DeepDiff`.
2. **Desempate semántico con IA (BYOK):** infiere el grafo de relaciones (`Rol → Endpoint → Entidad`), genera hipótesis de control de acceso y desempata casos ambiguos evitando reglas rígidas por framework.
3. **`PIIScrubber` local y determinista:** redacta DNI/NIE/CIF/VAT, IBAN, emails, teléfonos, tarjetas (Luhn), JWTs, cookies y tokens **antes** de que cualquier *digest* estructural salga del equipo.

---

## Resultados verificados de benchmark

Medición definitiva sobre aplicaciones vulnerables reales ejecutadas en local sin `dry_run`, comparando el **Baseline Mock (post-fix)** frente a **`Gemini-3.5-Flash (RC)`** (`temperature=0.0`):

| Aplicación | Configuración | TP | FP | TN | FN | Precision | Recall | F1-Score | FPR | Tokens totales | Coste (USD) | Alucinaciones |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **VAmPI** | Mock (post-fix) | 3 | 4 | 3 | 2 | 0.4286 | 0.6000 | 0.5000 | 0.5714 | 500 | \$0.000000 | 0 |
| **VAmPI** | **Gemini-3.5-Flash (RC)** | **4** | **0** | **5** | **1** | **1.0000** | **0.8000** | **0.8889** | **0.0000** | 6,779 | \$0.005892 | 0 |
| **Juice Shop** | Mock (post-fix) | 3 | 2 | 2 | 1 | 0.6000 | 0.7500 | 0.6667 | 0.5000 | 500 | \$0.000000 | 0 |
| **Juice Shop** | **Gemini-3.5-Flash (RC)** | **3** | **0** | **4** | **1** | **1.0000** | **0.7500** | **0.8571** | **0.0000** | 6,619 | \$0.003344 | 0 |
| **DVGA** | Mock (post-fix) | 1 | 2 | 1 | 2 | 0.3333 | 0.3333 | 0.3333 | 0.6667 | 500 | \$0.000000 | 0 |
| **DVGA** | **Gemini-3.5-Flash (RC)** | **2** | **0** | **1** | **1** | **1.0000** | **0.6667** | **0.8000** | **0.0000** | 5,322 | \$0.003791 | 0 |
| **TOTAL (Micro)** | Mock (post-fix) | 7 | 8 | 6 | 5 | 0.4667 | 0.5833 | 0.5185 | 0.5714 | 1,500 | \$0.000000 | 0 |
| **TOTAL (Micro)** | **Gemini-3.5-Flash (RC)** | **9** | **0** | **10** | **3** | **1.0000** | **0.7500** | **0.8571** | **0.0000** | **18,720** | **\$0.013027** | **0** |

> **Latencia LLM total (3 apps):** `103.574 s` · **0 falsos positivos** · **0 alucinaciones filtradas**.

### Transparencia sobre los 3 falsos negativos (FN)

Preferimos reportar las limitaciones reales con total honestidad:

1. **VAmPI — `DELETE /users/v1/{slug}` (`200→401`):** el endpoint aplicó control de acceso efectivo en *runtime* para `user_a`, por lo que el verificador lo clasificó como `SECURE`.
2. **OWASP Juice Shop — `DELETE /api/Feedbacks/{id}`:** no quedó registrado en la captura HAR de entrada porque `POST /api/Feedbacks/` devolvió HTTP `500` durante el sembrado de datos.
3. **DVGA — `POST /graphql#paste` (`200→200`):** el verificador lo clasificó como `SECURE` al observar respuesta idéntica sobre `/graphql` sin datos privados ni identificadores de objeto diferenciadores.

---

## Arquitectura Local-First y Privacidad

Todo el análisis de tráfico y la persistencia ocurren exclusivamente en tu equipo (`127.0.0.1`), sin necesidad de instalar Python, Node.js, Rust ni Docker:

```text
+-------------------------------------------------------------------+
|               TU EQUIPO (Windows 10/11 x64 — 127.0.0.1)           |
|                                                                   |
|  Capturas .har ──► Parser + ScopeGuard + Anti-SSRF/XXE            |
|                         │                                         |
|                         ├──► Tokens / Cookies (SOLO en RAM)       |
|                         ├──► SQLite WAL (%LOCALAPPDATA%\BOLA-...) |
|                         ├──► Windows Credential Manager (BYOK)    |
|                         ▼                                         |
|                  PIIScrubber determinista                         |
+-------------------------│-----------------------------------------+
                          │  (solo digest estructural anonimizado)
                          ▼
            Proveedor LLM BYOK elegido por ti
         (Google Gemini / OpenAI / Anthropic)
```

- **Arranque en frío medido:** `5.732 s` · **RAM en reposo:** `199.43 MB` · **Pico RAM E2E:** `207.11 MB` · **Apagado limpio:** `0.516 s` sin procesos huérfanos.
- **Seguridad garantizada en todos los planes:** `PIIScrubber`, `ScopeGuard` y la protección anti-SSRF/XXE permanecen **activos al 100 %** tanto en Free como en futuros planes comerciales.

---

## Estado de la Beta Pública (`v2.0.0-rc1`) y Descarga

### Qué puedes probar hoy gratis (Plan Free + BYOK)

- **Modo BYOK** (*Bring Your Own Key*): conecta tu propia API Key de **Google Gemini** (por ejemplo, el nivel gratuito de Google AI Studio), **OpenAI** o **Anthropic**, guardada de forma segura en el **Administrador de credenciales de Windows** (`keyring`).
- **Ingesta:** archivos `HAR 1.2 (.har)` con hasta **1 proyecto activo** y **15 endpoints únicos por auditoría**.
- **Análisis visual:** grafo interactivo `Rol → Endpoint → Entidad`, verificación diferencial lado a lado, PoC `cURL` redactado y detección BOLA.
- **Exportación:** informes en **Markdown (`.md`)**.

### Qué llegará próximamente en v2.0 (GA comercial)

> *Las licencias de pago y recargas aún no están activadas en esta beta pública `v2.0.0-rc1`.*

- **Plan Pro / Team (próximamente en GA):** proyectos y endpoints ilimitados, ingesta **Burp Suite XML**, **Postman v2.1** y **OpenAPI 3.x**, auditoría **GraphQL y BOPLA**, seguimiento de regresiones, exportación **SARIF 2.1.0** y **HTML/PDF White-Label**, integraciones (**Jira Cloud**, **GitHub Issues**, **Slack** y **Webhooks HMAC**) y periodo de gracia offline de **14 días**.
- **Créditos Gestionados IA (próximamente en GA):** ejecución sin necesidad de aportar tu propia API Key.

### Descarga e integridad (`SHA-256`)

Descarga el instalador **`BOLA-Auditor_2.0.0_x64-setup.exe`** (`44,582,035 bytes` / `42.52 MB`) desde la sección de **[GitHub Releases](https://github.com/brais21/bola-auditor-releases/releases)**.

Verifica siempre la integridad del archivo descargado en PowerShell antes de ejecutarlo y comprueba que coincide exactamente con [`SHA256SUMS.txt`](SHA256SUMS.txt):

```powershell
Get-FileHash .\BOLA-Auditor_2.0.0_x64-setup.exe -Algorithm SHA256
```

Hash `SHA-256` oficial publicado para `v2.0.0-rc1`:

```text
bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3  BOLA-Auditor_2.0.0_x64-setup.exe
```

### Transparencia sobre Windows SmartScreen y VirusTotal

Esta build beta (`v2.0.0-rc1`) **aún no cuenta con firma digital Authenticode** (prevista con Azure Artifact Signing antes de GA pública). Por ello, Windows Defender SmartScreen puede mostrar *"Windows protegió su PC / Editor desconocido"*.

En el [informe público de VirusTotal](https://www.virustotal.com/gui/file/bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3) figuran **`2/63` detecciones** basadas en clasificadores heurísticos / *machine learning*:

- **Microsoft:** `Trojan:Win32/Wacatac.B!ml`
- **Trapmine:** `Suspicious.low.ml.score`

Los **`61/63` motores restantes** (incluidos BitDefender, CrowdStrike Falcon, Avast, AVG y Elastic) no reportan detecciones. Estas alertas ML junto con las etiquetas `overlay` y `obfuscated` suelen producirse en instaladores NSIS que empaquetan binarios compilados con Nuitka sin firma de código.

Si quieres evaluarlo con total tranquilidad mientras se añade la firma Authenticode:

1. Verifica que el hash `SHA-256` local coincide carácter a carácter con el publicado arriba.
2. Si lo prefieres, pruébalo primero dentro de **Windows Sandbox** (sin acceso a tus datos ni red interna).
3. Ten en cuenta que, al figurar `Wacatac.B!ml`, Microsoft Defender puede poner en cuarentena o bloquear la ejecución del instalador sin firma; puedes añadir una exclusión temporal solo bajo tu criterio o esperar a la build firmada de GA. En SmartScreen, el aviso se omite mediante **Más información → Ejecutar de todas formas**.

---

## Capturas de pantalla

### Grafo Semántico (`Rol → Endpoint → Entidad`)

![Vista del Grafo Semántico en BOLA-Auditor Desktop](assets/screenshot_graph.png)

### Hallazgos y Diff Diferencial redactado

![Vista de Hallazgos y Diff Diferencial en BOLA-Auditor Desktop](assets/screenshot_findings.png)

---

## Documentación y Feedback

- **[Guía de Usuario completa (`docs/USER_GUIDE.md`)](docs/USER_GUIDE.md)** — instalación, configuración de `ScopeGuard`, BYOK y primer escaneo.
- **[Notas de versión (`CHANGELOG.md`)](CHANGELOG.md)** — cambios incluidos en `v2.0.0-rc1`.
- **[Política de seguridad (`SECURITY.md`)](SECURITY.md)** — reporte responsable de vulnerabilidades.
- **[Avisos de terceros (`THIRD_PARTY_NOTICES.md`)](THIRD_PARTY_NOTICES.md)** — licencias de dependencias incluidas.
- **Reportar un problema o compartir feedback:** abre un issue mediante nuestras plantillas estructuradas en **[Issues](https://github.com/brais21/bola-auditor-releases/issues/new/choose)**:
  - **Bug Report** (instalación, arranque, scope, auditoría, UI o exportación).
  - **Reporte de Falso Positivo / Falso Negativo (FP/FN)** — clave para afinar el motor diferencial.
  - **Beta Feedback** — experiencia en los primeros 5 minutos y prioridades Pro.
