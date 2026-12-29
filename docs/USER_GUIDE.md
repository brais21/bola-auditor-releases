# Guía de Usuario — BOLA-Auditor Desktop v2.0.0-rc1

Guía práctica orientada a **pentesters**, **auditores de seguridad** y **equipos de AppSec** para instalar, configurar y operar **BOLA-Auditor Desktop v2.0.0-rc1** en Windows x64.

> **Referencias relacionadas:**
> - [Resumen y descarga (`README.md`)](../README.md)
> - [Política de seguridad (`SECURITY.md`)](../SECURITY.md)
> - [Notas de versión (`CHANGELOG.md`)](../CHANGELOG.md)

---

## Tabla de contenidos

1. [Qué es BOLA-Auditor Desktop y arquitectura de privacidad (Local-First)](#1-qué-es-bola-auditor-desktop-y-arquitectura-de-privacidad-local-first)
2. [Requisitos e instalación en Windows](#2-requisitos-e-instalación-en-windows)
3. [Primer arranque y configuración esencial (en menos de 5 minutos)](#3-primer-arranque-y-configuración-esencial-en-menos-de-5-minutos)
4. [Flujo de trabajo paso a paso: tu primera auditoría BOLA](#4-flujo-de-trabajo-paso-a-paso-tu-primera-auditoría-bola)
5. [Planes Free vs. Pro (próximamente en GA)](#5-planes-free-vs-pro-próximamente-en-ga)
6. [Solución de problemas frecuentes (Troubleshooting)](#6-solución-de-problemas-frecuentes-troubleshooting)

---

## 1. Qué es BOLA-Auditor Desktop y arquitectura de privacidad (Local-First)

**BOLA-Auditor Desktop** es una aplicación de escritorio para Windows que automatiza el descubrimiento y la verificación diferencial de vulnerabilidades de control de acceso en APIs **REST** y **GraphQL** —específicamente **BOLA/IDOR** (*OWASP API1:2023*), **BFLA** (*OWASP API5:2023*) y **BOPLA / Mass Assignment** (*OWASP API3:2023*)— combinando un grafo semántico asistido por IA con pruebas diferenciales aisladas entre roles (`user_a`, `user_b` y opcionalmente `admin`). Su arquitectura es **Local-First**: todo el parseo de tráfico, la base de datos SQLite, los secretos de sesión capturados y el verificador HTTP protegido por `ScopeGuard` se ejecutan exclusivamente en tu equipo sobre `127.0.0.1`, mientras que hacia la nube únicamente sale un *digest* estructural previamente anonimizado por `PIIScrubber`.

### Arquitectura de privacidad: qué se queda en tu equipo vs. qué sale

```text
+-------------------------------------------------------------------------+
|                    TU EQUIPO (Windows x64 — 127.0.0.1)                  |
|                                                                         |
|  [Capturas .har]                                                        |
|         |                                                               |
|         v                                                               |
|  [Parser + ScopeGuard + Anti-SSRF/XXE] ---> [Tráfico real / Tokens]     |
|        |                                      (SOLO en RAM efímera)     |
|        v                                                                |
|  [DeterministicPIIScrubber]  <-- Redacta ANTES de salir hacia el LLM    |
|    • DNI / NIE / CIF / VAT UE -> DNI_1                                  |
|    • IBAN                     -> IBAN_1                                 |
|    • Emails                   -> EMAIL_1                                |
|    • Teléfonos                -> PHONE_1                                |
|    • Tarjetas (Luhn)          -> CC_1                                   |
|    • JWTs                     -> JWT_1                                  |
|    • Bearer / API Keys /      -> SECRET_1                               |
|      passwords / cookies / etc.                                         |
|        |                                                                |
|        +-----------------------------+                                  |
|        v                             v                                  |
|  [SQLite WAL local]          [Digest anonimizado JSON]                  |
|  %LOCALAPPDATA%\BOLA-Auditor\        |                                  |
|   • db\bola_auditor.db               |  (Sin tráfico crudo ni secretos) |
|   • logs\bola-auditor.log            +----------------------------------+--+
|   • backups\                                                            |  |
|   • config\scope.json                                                   |  |
|   • config\license.json                                                 |  |
|                                                                         |  |
|  [Windows Credential Manager (keyring)]                                 |  |
|   • API Keys BYOK (Gemini / OpenAI / Anthropic)                         |  |
|   • Claves maestras locales (.desktop_jwt_secret / Fernet)              |  |
+-------------------------------------------------------------------------+  |
                                                                             v
                                                    +------------------------+
                                                    |   PROVEEDOR LLM BYOK   |
                                                    |  (Gemini, OpenAI o     |
                                                    |   Anthropic)           |
                                                    +------------------------+
```

| Dato o componente | ¿Sale del equipo? | Dónde reside |
| :--- | :--- | :--- |
| Archivos de captura crudos (`.har`) | **No** | Procesados en local; nunca se envían al LLM ni a la nube |
| Cookies, JWT y cabeceras de autenticación capturadas | **No** | Solo en memoria RAM durante la verificación |
| Base de datos SQLite y hallazgos redactados | **No** | `%LOCALAPPDATA%\BOLA-Auditor\db\bola_auditor.db` |
| API Keys BYOK y claves maestras locales | **No** | Windows Credential Manager (`keyring`, servicio `BOLA-Auditor-Desktop`) |
| *Digest* estructural de endpoints y esquemas | **Sí (anonimizado)** | Enviado al proveedor BYOK **solo después** de pasar por `DeterministicPIIScrubber` |

---

## 2. Requisitos e instalación en Windows

### Requisitos del sistema

- **Sistema operativo:** Windows 10 o Windows 11 de **64 bits (x64)**.
- **WebView2 Runtime:** Microsoft Edge WebView2. Viene preinstalado en Windows 11 y en la mayoría de equipos Windows 10 actualizados; si faltara, el propio instalador descarga e instala automáticamente el *bootstrapper* de forma silenciosa (`downloadBootstrapper`).
- **Sin dependencias externas:** **no** necesitas instalar Python, Node.js, Rust ni Docker para usar BOLA-Auditor Desktop.

### Instalación paso a paso

1. Descarga el instalador oficial: `BOLA-Auditor_2.0.0_x64-setup.exe` (`44,582,035 bytes` / `42.52 MB`).
2. Ejecútalo con doble clic:
   - Está configurado en modo **`currentUser`**: se instala en `%LOCALAPPDATA%\Programs\BOLA-Auditor` **sin solicitar permisos de administrador ni elevación UAC**.
   - Al iniciar, muestra el **selector de idioma** (`Spanish` / `English`).
   - Crea el acceso en el menú Inicio dentro de la carpeta **`BOLA-Auditor`**.

### Aviso sobre Windows SmartScreen, SHA-256 y VirusTotal

Esta build beta (`v2.0.0-rc1`) **aún no cuenta con firma Authenticode** (planificada antes de GA pública), por lo que Windows Defender SmartScreen puede mostrar el aviso *"Windows protegió su PC / Editor desconocido"*.

- **Análisis de VirusTotal (`v2.0.0-rc1`):** `https://www.virustotal.com/gui/file/bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3`

**Antes de ejecutarlo**, verifica siempre la integridad del instalador frente al archivo oficial [`SHA256SUMS.txt`](../SHA256SUMS.txt):

```powershell
Get-FileHash .\BOLA-Auditor_2.0.0_x64-setup.exe -Algorithm SHA256
```

Hash `SHA-256` esperado:

```text
bf6542495ab28b9c88ca79638ba159c33a5c2eea55e948be6c9e4738c7bdc8d3
```

Solo si coincide carácter a carácter, pulsa **Más información → Ejecutar de todas formas**.

> **Nota sobre actualizaciones automáticas:** el cliente de escritorio incluye soporte para actualizaciones firmadas, pero permanece desactivado durante esta beta pública.

### Ubicación de datos del usuario en Windows

La aplicación **nunca** escribe datos de usuario en la carpeta de instalación. Todo se almacena en `%LOCALAPPDATA%\BOLA-Auditor\`:

| Ruta | Propósito |
| :--- | :--- |
| `%LOCALAPPDATA%\BOLA-Auditor\db\bola_auditor.db` | Base de datos local SQLite (modo WAL con integridad referencial) |
| `%LOCALAPPDATA%\BOLA-Auditor\logs\bola-auditor.log` | Logs rotativos en JSON estructurado (máx. `5 MB`, hasta `3` copias) con redacción de secretos |
| `%LOCALAPPDATA%\BOLA-Auditor\backups\` | Copias de seguridad automáticas de SQLite previas a migraciones (retiene las `5` más recientes) |
| `%LOCALAPPDATA%\BOLA-Auditor\config\scope.json` | Configuración persistente de `ScopeGuard Desktop` (hosts autorizados, `allow_local_lab_bypass` y `default_dry_run`) |
| `%LOCALAPPDATA%\BOLA-Auditor\config\license.json` | Estado local de licencia autenticado con HMAC-SHA256 (nunca contiene claves ni tokens en texto plano) |
| `%LOCALAPPDATA%\BOLA-Auditor\tmp\` | Archivos temporales de operación |
| `%LOCALAPPDATA%\BOLA-Auditor\bola_auditor.lock` | Lockfile de instancia única (contiene PID y marca temporal) |

**¿Dónde se guardan las claves seguras?**
- Las **API Keys BYOK** (`gemini`, `openai`, `anthropic`) y las **claves maestras locales** (`.desktop_jwt_secret` y `.desktop_encryption_key`) se almacenan prioritariamente en el **Administrador de credenciales de Windows** (*Windows Credential Manager*) a través de `keyring` bajo el nombre de servicio **`BOLA-Auditor-Desktop`**.
- Si el sistema operativo no ofreciera un backend `keyring` usable:
  - Las API Keys BYOK pasan a **`session_memory`** (solo en RAM, no se persisten en disco y se pierden al cerrar la app).
  - Las claves maestras de respaldo se escriben con permisos ACL NTFS restringidos exclusivamente al usuario actual (`icacls /inheritance:r`).

---

## 3. Primer arranque y configuración esencial (en menos de 5 minutos)

### Pantalla de arranque, acceso directo y bandeja del sistema

1. Al abrir **BOLA-Auditor**, aparece brevemente la pantalla de arranque (*"Iniciando motor local de análisis…"* / *"Preparando base de datos local y verificando el entorno seguro en 127.0.0.1."*). En torno a **5–6 segundos** (el primer arranque puede tardar algo más mientras se inicializa SQLite) se carga automáticamente el panel principal.
2. **Sin login SaaS:** en modo escritorio la aplicación crea de forma automática un espacio local único (`Local Workspace`, rol `admin`, proyecto `Default Project`) y autentica la interfaz mediante un token efímero en cookie `HttpOnly` + `SameSite=Strict` (`bola_desktop_session`). El motor escucha únicamente en `127.0.0.1` en un puerto libre aleatorio.
3. **Bandeja del sistema:** el icono de BOLA-Auditor en el área de notificación ofrece dos acciones:
   - **`Mostrar / Abrir`** — restaura y enfoca la ventana principal (también funciona con clic izquierdo sobre el icono).
   - **`Salir`** — realiza un apagado ordenado: drena la cola local de tareas, ejecuta `PRAGMA wal_checkpoint(TRUNCATE)` en SQLite, elimina `bola_auditor.lock` y termina el proceso sin dejar procesos huérfanos.

> Si ocurre un fallo durante el inicio del motor, la pantalla de arranque muestra el detalle de diagnóstico junto con los botones **`Reintentar`** y **`Abrir carpeta de logs`**.

### Configuración de Scope (obligatoria antes de auditar objetivos reales)

En la barra lateral, abre **`Configuración`** y localiza la tarjeta **`Alcance de Auditoría Local (ScopeGuard Desktop)`** (`config/scope.json`):

1. **Hosts / dominios autorizados:** escribe cada hostname o IP explícita (sin esquema `https://`, sin puerto ni ruta; p. ej. `localhost`, `127.0.0.1` o `staging.miapi.local`) y pulsa **`Añadir host`**.
   - Límite máximo: **200 hosts**.
   - **Prohibidos permanentemente:** comodines (`*`), metadatos cloud (`169.254.169.254`, `169.254.170.2`, `fd00:ec2::254`, `metadata.google.internal`, `metadata.goog`, `metadata`, `instance-data`), direcciones link-local, `0.0.0.0`, multicast, reservadas y redirecciones fuera de scope.
2. **`Simulación por defecto (default_dry_run)`:** viene activado por defecto. Evita enviar tráfico HTTP real hasta que desmarques explícitamente **`Modo Dry-Run`** en cada auditoría.
3. **`Permitir auditoría en laboratorio local (allow_local_lab_bypass)`:**
   - Actívalo **únicamente** cuando audites laboratorios locales propios en `127.0.0.1`/`localhost` (como OWASP Juice Shop, VAmPI o crAPI) para omitir la verificación pública DNS/HTTP sobre los hosts declarados en la lista anterior.
   - Mantén esta casilla **desactivada** cuando trabajes contra entornos externos reales. Para esos dominios, usa la sección **`Dominios Autorizados (ScopeGuard)`** (registro y verificación criptográfica vía **`HTTP .well-known`** o **`DNS TXT`**).
   - Incluso con `allow_local_lab_bypass` activo, **todos los bloqueos anti-SSRF** contra metadatos cloud, rangos especiales y redirecciones fuera de scope siguen activos al 100 %.
4. Pulsa **`Guardar alcance local`**. `ScopeGuard` recarga `config/scope.json` en caliente sin necesidad de reiniciar.

### Configuración de motor de IA (modo BYOK)

En la beta pública `v2.0.0-rc1` el motor de IA funciona exclusivamente en modo **BYOK** (*Bring Your Own Key*) con **Google Gemini**, **OpenAI** o **Anthropic**, siempre protegido en local por `DeterministicPIIScrubber` antes de enviar cualquier *digest*:

1. Ve a **`Configuración` → `Proveedores LLM Locales (BYOK — Llavero del SO)`**.
   - El indicador superior confirma el almacén activo: **`backend: keyring`** (Windows Credential Manager) o `backend: session_memory`.
2. Introduce tu clave en el campo de **`Google Gemini`** (por ejemplo, una API Key gratuita de Google AI Studio), **`OpenAI`** o **`Anthropic`** y pulsa **`Guardar <Proveedor>`**.
   - Las claves se guardan directamente en el llavero seguro del sistema operativo (`keyring`); **nunca** se persisten en texto plano ni se muestran o pre-rellenan en la interfaz.
   - El estado cambia a **`Configurado (keyring)`**.
3. **Eliminar una clave:** pulsa **`Eliminar`** junto al proveedor.
4. **Comprobar conectividad:** en la sección **`Proveedor LLM del Proyecto (BYOK Cifrado)`** puedes fijar el proveedor predeterminado del proyecto y validar que responde correctamente pulsando **`Probar conexión`**.

> **Nota sobre Créditos Gestionados IA:** el servicio opcional de créditos gestionados (sin API Key propia) llegará próximamente en la release comercial **GA**; no está activo en esta beta `v2.0.0-rc1`.

---

## 4. Flujo de trabajo paso a paso: tu primera auditoría BOLA

### Paso 1 — Capturar tráfico de dos roles (`user_a`, `user_b` y opcionalmente `admin`)

Necesitas como mínimo **dos capturas separadas** (una para el usuario propietario `user_a` y otra para el usuario par/probador `user_b`). Si deseas comprobar escalada vertical **BFLA**, añade una tercera captura de un rol privilegiado (`admin`).

| Formato | Estado en `v2.0.0-rc1` | Extensión en UI | Uso recomendado |
| :--- | :--- | :--- | :--- |
| **`HAR 1.2 (.har)`** | **Incluido en Plan Free** | `.har` | Exportación rápida desde Chrome / Edge DevTools |
| **`Burp Suite XML (.xml)`** | Próximamente en GA (Pro / Team) | `.xml` | Flujo profesional desde Burp Suite (*Save items*) |
| **`Postman Collection v2.1 (.json)`** | Próximamente en GA (Pro / Team) | `.json` | Colecciones de API compartidas por desarrollo |
| **`OpenAPI 3.x (.json / .yaml)`** | Próximamente en GA (Pro / Team) | `.json`, `.yaml`, `.yml` | Especificaciones de contratos API |

**Exportar `.har` desde Chrome / Edge DevTools (Plan Free):**
1. Abre dos perfiles separados o ventanas de incógnito independientes (una para `user_a`, otra para `user_b` y, opcionalmente, una tercera para `admin`) para evitar contaminación de cookies.
2. Pulsa `F12` → pestaña **Red (Network)** → marca **Preserve log** (*Conservar registro*) y limpia el historial.
3. Inicia sesión como `user_a`, interactúa con recursos propios (listar, consultar por ID, crear/editar un recurso de prueba), haz clic derecho en cualquier petición → **Save all as HAR with content** y guárdalo como `user_a.har`.
4. Repite exactamente el mismo flujo en la sesión aislada de `user_b` (`user_b.har`) y, si aplica, en la sesión administrativa (`admin.har`).

**Consejos para capturas limpias:**
- Incluye en `user_a` operaciones de **creación o lectura sobre recursos propios** (p. ej. `GET /api/orders/1042`, `GET /api/users/101/profile`) para que el motor pueda extraer IDs reales y relaciones de propiedad.
- Asegúrate de que la captura de `user_b` contiene una **sesión autenticada válida** (cookie o token JWT vigente) y peticiones al mismo conjunto de endpoints con sus propios recursos.
- Evita mezclar dos cuentas en el mismo archivo de captura y nunca subas archivos `*.har` con tráfico real a repositorios Git.

### Paso 2 — Crear proyecto y lanzar la auditoría

1. En la barra lateral, elige el **`Proyecto activo`** *(en Plan Free existe el límite de 1 proyecto activo)*.
2. Pulsa **`Nueva Auditoría`** para abrir el modal **`Nueva Auditoría Multi-Formato`**:
   - Verifica el indicador superior **`PII Scrubber RGPD activo`**.
   - Selecciona **`Formato de ingesta`**: **`HAR 1.2 (.har)`**.
   - Arrastra o selecciona las capturas obligatorias **`Captura user_a`** y **`Captura user_b`**, y la opcional **`Captura admin`**.
   - Rellena **`Aplicación objetivo`**, **`Nombre de auditoría (opcional)`** y **`Base URL objetivo (opcional)`**. Bajo la URL verás el estado del dominio (`Modo Lab Local`, `Dominio verificado` o `Dominio '<host>' pendiente de verificación DNS/HTTP`).
   - En **`Proveedor LLM (BYOK)`**, elige tu proveedor configurado (`Google Gemini`, `OpenAI` o `Anthropic`).
   - Configura las tres casillas de control:
     - **`Modo Dry-Run`:** marcado por defecto. Simula la ejecución y valida políticas **sin reenviar tráfico HTTP real** al objetivo. Desmárcalo únicamente cuando hayas confirmado el scope y quieras ejecutar una auditoría activa.
     - **`Solo métodos seguros`:** marcado por defecto. Impide ejecutar métodos mutantes (`POST`, `PUT`, `PATCH`, `DELETE`) en pruebas activas para evitar alterar datos.
     - **`Adjudicador LLM`:** habilita el desempate semántico opcional en casos ambiguos tras la evaluación determinista.
3. Pulsa **`Lanzar Auditoría`**.
4. El progreso se actualiza en tiempo real vía **Server-Sent Events (SSE)** recorriendo las fases:
   - `Pendiente` (`pending`) → `Parseando captura` (`parsing`) → `Inferencia LLM` (`analyzing`) → `Verificando` (`verifying`) → `Completada` (`completed`) — o `Fallida` (`failed`) / `Cancelada` (`cancelled`).

### Paso 3 — Analizar resultados

#### Grafo de relaciones (`Grafo Semántico`)

La vista **`Grafo Semántico`** representa de izquierda a derecha (**`Rol`** → **`Endpoint`** → **`Entidad`**) la superficie analizada:
- Las aristas indican el tipo de relación (`owns`, `reads`, `mutates` —animada— o `references_id`).
- El borde de cada nodo se colorea según el peor veredicto asociado: rojo (`VULNERABLE`), ámbar (`NEEDS_REVIEW`), verde (`SECURE`) o gris (`SKIPPED`).
- Haz clic sobre cualquier nodo para abrir el panel lateral con los **hallazgos asociados**, códigos HTTP (`baseline / test`), severidad y resumen de evidencia.
- Usa **`Reordenar grafo`** (arriba a la derecha) si deseas restablecer el diseño automático.

#### Inspección detallada (`Regresiones & Hallazgos`)

La vista **`Regresiones & Hallazgos`** muestra la tabla completa con columnas: `OWASP`, `Endpoint`, `Regresión`, `CVSS`, `Roles`, `HTTP`, `Veredicto` y `Severidad`.

| Veredicto | Significado |
| :--- | :--- |
| **`VULNERABLE`** | El actor no propietario o de menor privilegio (`tester_role`) obtuvo acceso indebido a datos o acciones pertenecientes a `owner_role`, confirmado por la verificación diferencial. |
| **`SECURE`** | El endpoint rechazó correctamente el acceso cruzado o de menor privilegio según la política esperada. |
| **`NEEDS_REVIEW`** | Respuesta ambigua, código inesperado o similitud estructural parcial que requiere validación manual por parte del pentester. |
| **`SKIPPED`** | Prueba omitida (por ejemplo, método mutante bloqueado por `Solo métodos seguros`, host fuera de alcance, falta de contexto o simulación `Dry-Run` sin tráfico real). |

**Al expandir una fila** podrás revisar:
- **`Justificación y Evidencia`**, **`Hipótesis LLM`**, vector **`CVSS v3.1`**, fuente de adjudicación (`deterministic` / `llm_semantic`), porcentaje de similitud e indicador `Simulado en Dry-Run` cuando corresponda.
- **`Recomendación de Remediación`** renderizada en Markdown.
- **`PoC cURL Redactado`** con el botón **`Copiar PoC cURL (redactado)`** (usa `<TESTER_TOKEN>` en lugar del token real).
- Comparación lado a lado de **`Cuerpo Baseline Redactado`** (`owner_role`) y **`Cuerpo Prueba Redactado`** (`tester_role`).
- **`Diff Estructural (DeepDiff)`** en formato JSON.

### Paso 4 — Exportar informes

En la barra superior de **`Regresiones & Hallazgos`**:

- **`Markdown` (`.md`)** — incluido en el **Plan Free** de esta beta pública.
- **`HTML` / `PDF` White-Label** y **`SARIF 2.1.0`** — previstos para el plan **Pro / Team** en **GA**.

---

## 5. Planes Free vs. Pro (próximamente en GA)

> **Estado en `v2.0.0-rc1`:** la beta pública funciona de forma gratuita en **Plan Free + BYOK**. Los planes de pago (**Pro / Team**) y **Créditos Gestionados IA** estarán disponibles próximamente en la release comercial **GA**.

| Capacidad | Plan `Free` (disponible hoy) | Plan `Pro` / `Team` (próximamente en GA) |
| :--- | :--- | :--- |
| Proyectos activos | **1** | **Ilimitados** |
| Endpoints únicos por auditoría | **15** | **Ilimitados** |
| Formatos de ingesta | **`har`** | **`har`**, **`burp_xml`**, **`postman`**, **`openapi`** |
| Formatos de exportación | **`md`** (Markdown) | **`md`**, **`html`**, **`pdf`** (White-Label), **`sarif`** (2.1.0) |
| Auditoría GraphQL y BOPLA | No | **Incluido** |
| Tracking de regresiones | No | **Incluido** (`NEW`, `PERSISTENT`, `REOPENED`, `FIXED`) |
| Integraciones externas | No | **Incluido** (Jira Cloud, GitHub Issues, Slack, Webhook HMAC) |
| Licencia offline (gracia máxima) | No aplica (Free gratuito) | **14 días** |
| **`PIIScrubber`** | **100 % activo** | **100 % activo** |
| **`ScopeGuard`** | **100 % activo** | **100 % activo** |
| **Defensas anti-SSRF / XXE** | **100 % activas** | **100 % activas** |

> **Garantía inviolable:** ninguna característica de privacidad o contención (`PIIScrubber`, `ScopeGuard` ni protección anti-SSRF/XXE) se limita o degrada jamás en el plan **Free**.

---

## 6. Solución de problemas frecuentes (Troubleshooting)

### Tabla de diagnóstico rápido

| Síntoma / Error | Causa probable | Solución |
| :--- | :--- | :--- |
| **HTTP `402` — `FEATURE_REQUIRES_PRO`** | Has alcanzado un límite del plan Free (más de `1` proyecto o más de `15` endpoints únicos) o intentaste usar una función reservada a Pro (XML/Postman/OpenAPI, HTML/PDF/SARIF, regresiones o integraciones). | Pulsa **`Seguir en Free`** (tus datos previos siguen intactos). Para probar en Free en esta beta, usa formato `HAR` con ≤ 15 endpoints y exporta en `Markdown`. |
| **Error `401` / `403` del proveedor LLM** | API Key inválida, revocada o sin permisos activos. | Reemplaza la clave en **`Configuración` → `Proveedores LLM Locales (BYOK — Llavero del SO)`** y comprueba la conexión con **`Probar conexión`**. |
| **Error `429` del proveedor LLM** | Límite de cuota o tasa de peticiones alcanzado tras agotar reintentos automáticos. | Espera unos segundos antes de relanzar la auditoría, revisa tu cuota en el proveedor o cambia temporalmente a otro proveedor BYOK (`Google Gemini`, `OpenAI` o `Anthropic`). |
| **Timeout del proveedor LLM** | Latencia elevada o problemas de conectividad hacia el proveedor LLM. | Verifica tu conexión a internet o proxy corporativo. El timeout por defecto es **`60 s`**. |
| **Host bloqueado por `ScopeGuard`** | El host no está en `allowed_hosts`, usa un comodín `*`, apunta a metadatos cloud (`169.254.169.254`), o carece de verificación DNS/HTTP sin `allow_local_lab_bypass`. | Añade el host exacto (sin esquema ni puerto) en **`Configuración` → `Alcance de Auditoría Local (ScopeGuard Desktop)`** y pulsa **`Guardar alcance local`**. |
| **Todos los hallazgos salen como `SKIPPED` o indican `Simulado en Dry-Run`** | **`Modo Dry-Run`** (o `default_dry_run`) estaba activo, o **`Solo métodos seguros`** bloqueó endpoints `POST`/`PUT`/`PATCH`/`DELETE`. | Desmarca **`Modo Dry-Run`** al crear la auditoría si el objetivo está en tu scope autorizado y deseas enviar tráfico real. |
| **`Ya existe otra instancia de BOLA-Auditor Desktop en ejecución`** | Ya hay una ventana/proceso abierto (posiblemente minimizado en la bandeja del sistema). | Haz clic en el icono de **BOLA-Auditor** en la bandeja del sistema → **`Mostrar / Abrir`**. |
| **Auditoría marcada como `Fallida` tras cierre abrupto** | El PC se apagó o la aplicación se cerró mientras la auditoría estaba en ejecución. | Recuperación automática normal: SQLite marca las ejecuciones huérfanas como `failed` para evitar bloqueos. Relanza la auditoría. |

### Logs de diagnóstico y soporte

- **Archivo principal:** `%LOCALAPPDATA%\BOLA-Auditor\logs\bola-auditor.log`
- **Rotación automática:** hasta `5 MB` por archivo y `3` archivos históricos (`.log.1`, `.log.2`, `.log.3`).
- **Privacidad en logs:** redactan automáticamente el token efímero local, API keys conocidas (`AIza...`, `sk-...`, `ghp_...`), cabeceras `Bearer`/`Basic`, `Cookie`/`Set-Cookie`, JWTs y campos sensibles (`password`, `secret`, `token`, `api_key`).
- Antes de compartir un fragmento de log en un Issue, **verifica manualmente que no incluye nombres de hosts confidenciales ni datos de clientes**.

### Copia de seguridad y desinstalación limpia

- **Respaldar tus datos:** cierra **BOLA-Auditor** desde la bandeja del sistema (**`Salir`**) y copia `%LOCALAPPDATA%\BOLA-Auditor\`.
- **Desinstalar:** **Configuración de Windows → Aplicaciones → BOLA-Auditor → Desinstalar**. Esto conserva tus datos en `%LOCALAPPDATA%\BOLA-Auditor\`.
- **Borrado completo (opcional):** tras desinstalar, elimina manualmente `%LOCALAPPDATA%\BOLA-Auditor\` y, si lo deseas, borra las entradas bajo `BOLA-Auditor-Desktop` en **Administrador de credenciales de Windows**.
