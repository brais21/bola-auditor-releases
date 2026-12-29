# Prueba BOLA-Auditor en 2 minutos con el Demo Pack (modo Dry Run)

Este directorio contiene dos capturas **HAR 1.2 100 % sintéticas** contra el dominio ficticio RFC 2606 `https://api.demo-shop.example` (**cero PII real, cero tokens válidos**):

- `demo_user_a.har` (`user_a`, `alice@demo-shop.example`, `DEMO_TOKEN_ONLY_USER_A`)
- `demo_user_b.har` (`user_b`, `bob@demo-shop.example`, `DEMO_TOKEN_ONLY_USER_B`)

Incluyen **5 endpoints únicos** (dentro del límite de **15 endpoints** del **Plan Free**):

| Endpoint | Caso que representa | Respuesta |
| :--- | :--- | :---: |
| `GET /api/orders/{id}` (`/1001` y `/1002`) | **BOLA clásico** (pedido privado de cada usuario) | `200 OK` |
| `GET /api/invoices/{id}` (`/5001` y `/5002`) | Recurso privado asociado a un pedido | `200 OK` |
| `GET /api/me` | Perfil propio seguro (no debe generar FP) | `200 OK` |
| `GET /api/products` | Catálogo público compartido | `200 OK` |
| `GET /api/admin/audit-logs` | Control vertical limpio (denegación BFLA) | `403 Forbidden` |

---

## Guía exprés en 5 pasos

1. **Abre BOLA-Auditor Desktop** tras completar la instalación en Windows x64 (consulta [`../docs/USER_GUIDE.md`](../docs/USER_GUIDE.md) si es tu primer arranque).
2. **Configura tu proveedor BYOK** en **Configuración → Proveedores LLM Locales (BYOK — Llavero del SO)**: añade una API Key de **Google Gemini** (p. ej. nivel gratuito de Google AI Studio), **OpenAI** o **Anthropic**.
3. **Pulsa `Nueva Auditoría`** en el panel principal:
   - Formato de ingesta: **`HAR 1.2 (.har)`**.
   - **Captura `user_a`:** selecciona `demo_user_a.har`.
   - **Captura `user_b`:** selecciona `demo_user_b.har`.
   - **Aplicación objetivo:** `Demo Shop`.
   - **Base URL objetivo:** `https://api.demo-shop.example`.
4. **Deja marcado `Modo Dry-Run` y `Solo métodos seguros`**, y pulsa **`Lanzar Auditoría`**.
   - En modo **Dry Run** no se abre ningún socket ni se envía tráfico HTTP real: puedes explorar el **Grafo Semántico** (`Rol → Endpoint → Entidad`), la redacción automática de `PIIScrubber` y los **casos de prueba generados** sin levantar ningún servidor local.
5. **Revisa el resultado y exporta el informe** en formato **Markdown (`.md`)** desde la vista **Regresiones & Hallazgos**.

> **¿Encontraste algo inesperado o quieres dar feedback?** Usa las plantillas de [Issues](https://github.com/brais21/bola-auditor-releases/issues/new/choose) (Bug Report, FP/FN Report o Beta Feedback).
