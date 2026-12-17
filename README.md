# Clínica Lumina — Proyecto Integrador (AI Automation Avanzado)

Proyecto integrador evolutivo de la diplomatura **AI Automation Avanzado (Coderhouse)** desarrollado por **Santiago Bermúdez**.

**Clínica Lumina** es una clínica ficticia de medicina estética y dermatología ubicada en Belgrano, CABA. El sistema evoluciona módulo a módulo desde un agente autónomo base (M1) hacia una arquitectura multi-agente (M2) y memoria persistente con resumen estructurado (M3).

## Estructura del repositorio

```text
coderhouse-automatizacion/
├── .gitignore
├── README.md
├── docs/
│   └── README.md
├── entregas/
│   ├── modulo-02/
│   │   └── preentrega_modulo2_bermudez_santiago.pdf
│   └── modulo-03/
│       └── PreEntrega_Modulo3_Bermudez_Santiago.pdf
├── prompts/
│   ├── system_prompt_v1.md
│   ├── modulo-02/
│   │   ├── manager_triaje.md
│   │   ├── worker1_consultas_turnos.md
│   │   └── worker2_protocolos_alarma.md
│   └── modulo-03/
│       ├── manager_triaje_memoria.md
│       └── resumen_memoria_json.md
└── workflows/
    ├── checkpoint1_santiago_bermudez.json
    ├── modulo-02/
    │   ├── manager_modulo2_santiago_bermudez.json
    │   ├── worker1_consultas_turnos_santiago_bermudez.json
    │   └── worker2_protocolos_alarma_santiago_bermudez.json
    └── modulo-03/
        └── manager_modulo3_santiago_bermudez.json
```

## Estado por módulo

| Módulo | Entregable principal | Estado |
| :--- | :--- | :--- |
| **M1 — Preentrega 1** | `workflows/checkpoint1_santiago_bermudez.json` | Publicado (`v1.0-preentrega1`) |
| **M2 — Preentrega 2** | `entregas/modulo-02/preentrega_modulo2_bermudez_santiago.pdf` + 3 JSONs en `workflows/modulo-02/` | Publicado (`v2.0-preentrega2`) |
| **M3 — Preentrega 3** | `entregas/modulo-03/PreEntrega_Modulo3_Bermudez_Santiago.pdf` + Manager en `workflows/modulo-03/` | Publicado (`v3.0-preentrega3`) |

## Módulo 1 — Preentrega 1 (Checkpoint 1): Agente Autónomo Base

Implementa un agente autónomo único en **n8n** (`workflows/checkpoint1_santiago_bermudez.json`) para triaje inicial, prevención de duplicados en Google Sheets y registro de observabilidad en Telegram.

- **Disparador:** Chat Trigger (`Al recibir mensaje de chat`).
- **Agente:** AI Agent en modo `Tools Agent` con `Max Iterations = 8` y prompt modular en `prompts/system_prompt_v1.md`.
- **Modelo y Memoria:** Groq Chat Model (`ai_languageModel`) + Memoria Simple con ventana de 10 mensajes (`ai_memory`).
- **Herramientas laterales (`ai_tool`):** `buscar_consulta_clinica` y `registrar_consulta_clinica` sobre la hoja `Consultas` en Google Sheets.
- **Observabilidad:** `Telegram - Registro` envía el log de cada ejecución.

## Módulo 2 — Preentrega 2 (Checkpoint 2): Arquitectura Multi-Agente (Manager-Worker)

Evoluciona el agente del Módulo 1 hacia una arquitectura modular **Manager-Worker** con sub-workflows independientes en **n8n**, contratos de datos JSON mínimos viables, validación de confianza, manejo de errores y auditoría centralizada.

- **Manager Orquestador (`workflows/modulo-02/manager_modulo2_santiago_bermudez.json`):** recibe el chat, clasifica intención con `Manager IA - Clasificador y Triaje` (`temperature: 0`, taxonomía cerrada: `TURNO_O_REGISTRO`, `CONSULTA_INFO`, `ALARMA_MEDICA`, `ESCALAR_HUMANO`), evalúa confianza (`>= 0.50`), limpia payloads con nodos `Set`, delega con *Wait for Sub-Workflow Completion*, gestiona errores y registra la traza en Telegram.
- **Worker 1 (`workflows/modulo-02/worker1_consultas_turnos_santiago_bermudez.json`):** verifica duplicados y registra nuevas solicitudes en Google Sheets, devolviendo `{"status": "success" | "error", ...}`.
- **Worker 2 (`workflows/modulo-02/worker2_protocolos_alarma_santiago_bermudez.json`):** bifurca entre `ALARMA_MEDICA` (registro urgente + alerta prioritaria en Telegram) y orientación clínica.
- **Prompts:** `prompts/modulo-02/manager_triaje.md`, `worker1_consultas_turnos.md` y `worker2_protocolos_alarma.md`.
- **Documentación:** `entregas/modulo-02/preentrega_modulo2_bermudez_santiago.pdf`.

## Módulo 3 — Preentrega 3: Memoria, Contexto y Persistencia

Evoluciona el Manager del Módulo 2 integrando persistencia externa desacoplada en Google Sheets (pestaña `Memoria_Sesiones`) mediante `workflows/modulo-03/manager_modulo3_santiago_bermudez.json`.

- **Aislamiento e inyección pasiva:** filtra estrictamente por `Session_ID` con `Always Output Data`, normaliza el contexto mediante los nodos `Edit Fields` (`Preparar Contexto Existente`, `Preparar Contexto Nuevo` y `Contexto Listo`) e inyecta `user_name`, `status` y `last_summary` (junto con `es_usuario_nuevo`, `datos_clave` y `cantidad_mensajes`) entre `[INICIO DE CONTEXTO COMPARTIDO]` y `[FIN DEL CONTEXTO COMPARTIDO]`.
- **Resumen condicional:** cuando la conversación supera los 5 intercambios, activa la rama `Resumir Memoria` (`prompts/modulo-03/resumen_memoria_json.md`) para devolver JSON estricto con `asunto_principal`, `puntos_clave` y `accion_requerida`, con actualización idempotente.
- **Esquema de persistencia (7 columnas):** `Session_ID`, `Fecha_Actualizacion`, `Nombre_Usuario`, `Estado_Caso`, `Resumen_Consolidado`, `Datos_Clave` y `Cantidad_Mensajes`.
- **Prompts:** `prompts/modulo-03/manager_triaje_memoria.md` y `resumen_memoria_json.md`.
- **Documentación:** `entregas/modulo-03/PreEntrega_Modulo3_Bermudez_Santiago.pdf`.

## Cómo importar en n8n

1. Abrí n8n → menú `...` → **Import from File** y seleccioná el archivo JSON del módulo que quieras ejecutar.
2. En **M2 y M3**, importá primero `worker1_consultas_turnos_santiago_bermudez.json` y `worker2_protocolos_alarma_santiago_bermudez.json`, y luego vinculá sus IDs en los nodos `Execute Workflow` del Manager.
3. Configurá tus propias credenciales (nunca subidas al repositorio).
4. Ejecutá una prueba manual desde el **Chat Trigger** y revisá el **Execution Log** en verde.

## Credenciales necesarias (sin valores)

- **Groq API:** en los nodos `Groq Chat Model` y `Groq Chat Model Resumen`.
- **Google Service Account:** en los nodos de Google Sheets (con acceso de edición a la planilla y pestañas `Consultas` y `Memoria_Sesiones`).
- **Telegram Bot API:** en los nodos de Telegram (configurá tu propio `chatId` de destino antes de ejecutar).

## Evidencias de ejecución

Las capturas del **Execution Log** por módulo se almacenan en [`docs/`](docs/) sin datos personales ni secretos.
