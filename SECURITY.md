# Política de Seguridad — BOLA-Auditor Desktop

Gracias por ayudarnos a mantener **BOLA-Auditor Desktop** seguro para toda la comunidad de pentesters y equipos de AppSec.

## Versiones con soporte

| Versión | Estado |
| :--- | :--- |
| `v2.0.0-rc1` (Beta Pública) | Recibe correcciones de seguridad |
| `< 2.0.0` | Sin soporte |

## Cómo reportar una vulnerabilidad

Si descubres un fallo de seguridad en **BOLA-Auditor Desktop** (por ejemplo: bypass de `ScopeGuard`, SSRF/XXE en los parsers, fuga de PII/secretos en el *digest* o en logs, ejecución arbitraria o escalada en el envoltorio de escritorio), **no abras un issue público**.

Usa cualquiera de estos dos canales privados:

1. **GitHub Security Advisories** *(preferido)*: ve a la pestaña **Security → Advisories → Report a vulnerability** de este repositorio.
2. **Correo electrónico de seguridad:** `braisgomezespineira@gmail.com` *(sustituir por la dirección oficial antes de publicar)*.

### Qué incluir en el reporte

- Versión exacta de BOLA-Auditor (`v2.0.0-rc1`) y versión de Windows.
- Descripción clara del impacto y componente afectado.
- Pasos mínimos reproducibles usando datos **sintéticos o ficticios** (nunca envíes tráfico real de clientes, API keys ni capturas sin anonimizar).
- Si procede, hash `SHA-256` del binario evaluado.

### Compromiso de respuesta

- Acuse de recibo inicial en un plazo objetivo de **72 horas**.
- Evaluación y triaje técnico en **7 días laborables**.
- Coordinación contigo antes de publicar cualquier aviso o parche corrector.

## Garantías de arquitectura en la beta

- **Contención por diseño (`ScopeGuard`):** bloquea comodines (`*`), metadatos cloud (`169.254.169.254`, `metadata.google.internal`, etc.), redirecciones fuera de alcance y exige `Dry-Run` por defecto.
- **Privacidad Local-First (`PIIScrubber`):** las capturas crudas, cookies y tokens nunca se envían al LLM ni se escriben en texto plano en SQLite o en logs.
- **Almacenamiento de claves:** las API Keys BYOK se almacenan en **Windows Credential Manager** (`keyring`).

## Verificación de integridad de descargas

Antes de ejecutar cualquier instalador descargado desde Releases, comprueba su firma `SHA-256` frente a [`SHA256SUMS.txt`](SHA256SUMS.txt):

```powershell
Get-FileHash .\BOLA-Auditor_2.0.0_x64-setup.exe -Algorithm SHA256
```

- **Análisis de VirusTotal (`v2.0.0-rc1`):** `https://www.virustotal.com/gui/file/bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3`
- **Aviso de firma Authenticode:** `v2.0.0-rc1` se distribuye sin firma de código Authenticode (en trámite previo a GA). Es posible que Windows SmartScreen muestre *"Editor desconocido"*; verifica siempre el hash `SHA-256` antes de ejecutar.

## Uso autorizado

BOLA-Auditor está diseñado exclusivamente para auditorías autorizadas y entornos de laboratorio controlados. El usuario es responsable de contar con permiso explícito antes de desactivar el modo `Dry-Run` contra cualquier objetivo.
