# BOLA-Auditor Desktop `v2.0.0-rc1` (Beta Pública)

Primera **beta pública** de **BOLA-Auditor Desktop** para **Windows 10/11 (x64)**: una aplicación **Local-First** para automatizar la auditoría diferencial de control de acceso (**BOLA/IDOR** y **BFLA** en la beta Free; **GraphQL** y **BOPLA** previstos en Pro/GA) sin instalar Python, Node.js, Rust ni Docker.

---

## Descarga y verificación de integridad

| Archivo | Tamaño | SHA-256 |
| :--- | ---: | :--- |
| **`BOLA-Auditor_2.0.0_x64-setup.exe`** | `42.52 MB` (`44,582,035 bytes`) | `bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3` |

- **Análisis de VirusTotal:** `https://www.virustotal.com/gui/file/bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3`
- **Checksums oficiales:** adjuntos en `SHA256SUMS.txt`.

Verifica el archivo descargado en **PowerShell** antes de ejecutarlo:

```powershell
Get-FileHash .\BOLA-Auditor_2.0.0_x64-setup.exe -Algorithm SHA256
```

Debe devolver exactamente:

```text
BF6542495AB28B9C88CA79638BA159C33A5C2EEA55E948BE6C9E4738C7BDC8D3
```

---

## Aviso sobre Windows SmartScreen

Esta compilación beta (`v2.0.0-rc1`) **todavía no dispone de firma digital Authenticode** (pendiente de activación con **Azure Artifact Signing** antes de la release comercial GA). Por este motivo, Windows Defender SmartScreen puede mostrar *"Windows protegió su PC / Editor desconocido"*.

**Solo después de confirmar que el hash `SHA-256` coincide**, pulsa **Más información → Ejecutar de todas formas**.

---

## Qué incluye esta Beta Pública

- **Instalación sin privilegios de administrador** (`currentUser`, arranque en frío `~5.7 s`, apagado limpio desde la bandeja del sistema).
- **Arquitectura Local-First:** tráfico, SQLite (modo WAL) y verificador diferencial ejecutados en `127.0.0.1`; **`PIIScrubber` determinista** activo al 100 % antes de enviar cualquier *digest* estructural al proveedor LLM.
- **Modo BYOK (*Bring Your Own Key*):** soporta **Google Gemini** (p. ej. API Key gratuita de Google AI Studio), **OpenAI** y **Anthropic**, guardados en el **Administrador de credenciales de Windows** (`keyring`).
- **Plan Free incluido:** hasta **1 proyecto activo**, **15 endpoints únicos por auditoría**, ingesta **`HAR 1.2 (.har)`**, **Grafo Semántico interactivo**, vista de **Diff Diferencial** y exportación en **Markdown (`.md`)**.
- **`ScopeGuard Desktop` visual:** modo `Dry-Run` activado por defecto, guardia de métodos mutantes y bloqueos anti-SSRF/XXE permanentes.
- **Benchmark verificado (VAmPI + Juice Shop + DVGA):** **Precision `1.0000` (0 FP), Recall `0.7500`, F1 `0.8571`** (`$0.013027` USD de coste LLM total).

---

## Cómo probarla en 2 minutos

1. **Con el Demo Pack sintético (sin servidor local):** descarga `demo_pack.zip` (o `demo_pack/demo_user_a.har` y `demo_pack/demo_user_b.har`), mantén marcado **`Modo Dry-Run`** y sigue los 5 pasos de [`demo_pack/README.md`](https://github.com/brais21/bola-auditor-releases/blob/main/demo_pack/README.md).
2. **Contra tu propio laboratorio autorizado:** añade `localhost` / `127.0.0.1` en **Configuración → Alcance de Auditoría Local (ScopeGuard Desktop)**, activa **`allow_local_lab_bypass`** únicamente para entornos locales propios, configura tu clave **BYOK** y lanza la auditoría con tus capturas `.har`.

---

## Limitaciones conocidas de `v2.0.0-rc1`

- **Solo Plan Free + BYOK activo:** los pagos, activación de licencias **Pro / Team** (Burp XML, Postman, OpenAPI, GraphQL, BOPLA, SARIF 2.1.0, HTML/PDF White-Label, integraciones Jira/GitHub/Slack, gracia offline de 14 días) y los **Créditos Gestionados IA** estarán disponibles próximamente en **GA**.
- **Solo Windows 10/11 x64:** aún sin soporte para macOS ni Linux en esta beta.
- **Firma Authenticode pendiente** (aviso SmartScreen descrito arriba).
- **Actualizaciones automáticas** desactivadas durante la beta pública.

---

## Ayúdanos a mejorar

Abre un Issue usando nuestras plantillas estructuradas en **[Issues](https://github.com/brais21/bola-auditor-releases/issues/new/choose)**:

- **Bug Report** — errores de instalación, arranque, scope, auditoría, UI o exportación.
- **Reporte de Falso Positivo / Falso Negativo (FP/FN)** — clave para afinar el motor diferencial.
- **Beta Feedback** — fricciones en los primeros 5 minutos y qué funciones Pro priorizarías.
