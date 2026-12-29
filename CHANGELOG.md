# Changelog — BOLA-Auditor Desktop

Todas las novedades relevantes de la distribución pública de **BOLA-Auditor Desktop**.

## [2.0.0-rc1] — Beta Pública (Windows x64)

Primera versión candidata pública de **BOLA-Auditor Desktop** empaquetada como aplicación nativa para **Windows 10/11 (x64)** sin dependencias externas (no requiere Python, Node.js, Rust ni Docker).

### Novedades principales

- **Instalador Windows x64 sin privilegios de administrador:** instalación en perfil de usuario (`currentUser`) con arranque rápido (`~5.7 s` en frío), icono oficial y apagado ordenado desde la bandeja del sistema sin dejar procesos huérfanos.
- **Arquitectura Local-First y privacidad reforzada:**
  - Todo el procesamiento de tráfico, base de datos SQLite (modo WAL) y verificador diferencial se ejecutan en `127.0.0.1` en puerto efímero aleatorio.
  - **`PIIScrubber` determinista** activo al 100 % para redactar identificadores personales, emails, teléfonos, IBAN, tarjetas (Luhn), JWTs y credenciales antes de enviar cualquier *digest* estructural al proveedor LLM.
  - Almacenamiento de **API Keys BYOK** en **Windows Credential Manager** (`keyring`).
- **Configuración visual de `ScopeGuard Desktop`:** gestión de hosts autorizados desde la interfaz, modo `Dry-Run` activado por defecto, guardia de métodos mutantes (`Solo métodos seguros`) y bloqueos anti-SSRF/XXE permanentes.
- **Motor híbrido de detección (BOLA / BFLA):**
  - Verificación diferencial con `DeepDiff` recursivo sobre JSON anidados y comparación simétrica de respuestas en memoria sin colisiones de placeholders PII.
  - Inferencia semántica y desempate asistido por IA con **modo BYOK** (**Google Gemini**, **OpenAI** o **Anthropic**).
  - Resultados de benchmark verificados sobre VAmPI, OWASP Juice Shop y DVGA: **Precision `1.0000` (0 FP), Recall `0.7500`, F1 `0.8571`**.
- **Visualización e informes:**
  - **Grafo Semántico** interactivo (`Rol → Endpoint → Entidad`).
  - Vista de **Hallazgos y Diff Diferencial** con PoC `cURL` redactado.
  - Exportación en **Markdown (`.md`)** incluida en el plan Free.
- **Transparencia de planes y estado de la beta:**
  - Disponible hoy de forma gratuita en **Plan Free + BYOK** (hasta 1 proyecto activo y 15 endpoints únicos por auditoría en formato `HAR 1.2`).
  - Las funciones **Pro / Team** (Burp XML, Postman, OpenAPI, GraphQL, BOPLA, seguimiento de regresiones, SARIF 2.1.0, White-Label HTML/PDF, integraciones Jira/GitHub/Slack y gracia offline de 14 días) y los **Créditos Gestionados IA** estarán disponibles próximamente en la release comercial **GA**.

### Notas conocidas de esta beta

- **Firma Authenticode pendiente:** el instalador aún no está firmado con Authenticode, por lo que Windows SmartScreen puede mostrar una advertencia de editor desconocido. Verifica siempre el hash `SHA-256` publicado en `SHA256SUMS.txt`.
- **Actualizaciones automáticas:** el soporte de actualizaciones firmadas está integrado, pero permanece desactivado durante esta beta pública.
- **Artefacto de `v2.0.0-rc1`:**
  - Archivo: `BOLA-Auditor_2.0.0_x64-setup.exe` (`44,582,035 bytes` / `42.52 MB`)
  - SHA-256: `bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3`
