# Clínica Lumina — Asistente de Triaje y Atención Inicial (Módulo 1)

Proyecto integrador de la diplomatura **AI Automation Avanzado (Coderhouse)** desarrollado por **Santiago Bermúdez**.

## Descripción del proyecto
**Clínica Lumina** es una clínica de medicina estética y dermatología ubicada en Belgrano, CABA. Este primer módulo implementa un agente autónomo en **n8n** orientado al triaje inicial, clasificación de consultas, prevención de duplicados en planilla operativa, escalamiento de alertas médicas y registro de observabilidad en Telegram.

## Estructura del repositorio
```text
.
├── .gitignore
├── README.md
├── prompts/
│   └── system_prompt_v1.md
└── workflows/
    └── checkpoint1_santiago_bermudez.json
```

## Arquitectura del flujo en n8n
1. **Disparador (`Al recibir mensaje de chat`):** `Chat Trigger` de n8n para recibir consultas entrantes.
2. **Agente autónomo (`Agente IA - Triaje Clínica Lumina`):** `AI Agent` en modo `Tools Agent` con `Max Iterations = 8` y prompt modular en Markdown.
3. **Modelo de lenguaje (`Groq Chat Model`):** conectado al agente mediante `ai_languageModel`.
4. **Memoria (`Memoria Simple`):** `Simple Memory` configurada con una ventana de 10 mensajes por sesión (`ai_memory`).
5. **Herramientas laterales (`ai_tool`):**
   - `buscar_consulta_clinica`: consulta primero la hoja `Consultas` en Google Sheets para verificar registros previos y evitar duplicados.
   - `registrar_consulta_clinica`: agrega una nueva fila en `Consultas` únicamente cuando no existe un registro previo abierto para el caso (`fecha`, `paciente`, `contacto`, `categoria`, `resumen`, `urgencia`, `estado`).
6. **Observabilidad (`Telegram - Registro`):** envía un resumen de cada ejecución (consulta recibida, respuesta del agente y marca temporal) al chat configurado.
7. **Respuesta al usuario (`Respuesta al chat`):** nodo `Set` que devuelve el campo `output` del agente a la interfaz del chat.

## Requisitos de configuración (sin secretos en el repositorio)
El archivo JSON exportado no contiene claves ni tokens privados. Al importarlo en n8n, vinculá tus propias credenciales:
- **Groq API** en `Groq Chat Model`.
- **Google Service Account** en `buscar_consulta_clinica` y `registrar_consulta_clinica` (con acceso a la planilla de Google Sheets y la pestaña `Consultas`).
- **Telegram Bot API** en `Telegram - Registro` (con tu `chatId` de destino).
