# Capacidades recomendadas para los bots de Kruvx

Esta tabla resume qué capacidades conviene habilitar para cada agente del equipo de adquisición de clientes de Kruvx.

| Capacidad | Raúl (`kruvx-raul`) | Canel (`kruvx-canel`) | Fidel (`kruvx-fidel`) |
|---|---:|---:|---:|
| Búsqueda web (Web Search) | Sí | Sí | Sí |
| Navegación web / Browser | Sí | Sí | Sí |
| Investigación de negocios y prospectos | Sí | Sí | Sí |
| Lectura de Gmail | No | No | Sí |
| Envío de Gmail | No | No | Sí |
| Gestión de correos y seguimiento | No | No | Sí |
| Gestión de archivos | Sí | Sí | Sí |
| Análisis de datos | Sí | Sí | Sí |
| Comunicación entre agentes | Sí* | Sí* | Sí* |

## Función de cada agente

- **Raúl — Prospecting Specialist / Scout:** encuentra negocios potenciales, investiga sus características, identifica oportunidades y prepara prospectos cualificados para Canel y Fidel.
- **Canel — Outreach & Sales Specialist / Closer:** analiza los prospectos, prepara estrategias y borradores de contacto personalizados, y ayuda a gestionar respuestas y objeciones. No envía correos por su cuenta.
- **Fidel — Sales Manager & Campaign Coordinator / Manager:** coordina el equipo, supervisa el proceso comercial y centraliza la gestión de Gmail, los contactos, los seguimientos y los resultados.

## Recomendaciones importantes

1. **Centraliza Gmail en Fidel.** Raúl y Canel no necesitan acceso al correo para realizar sus funciones principales. Fidel debe ser el único agente con permisos de lectura y envío.
2. **Empieza con aprobación humana.** Aunque Fidel tenga habilitado el envío de Gmail, configura el flujo para que solicite tu aprobación antes de enviar mensajes externos. La autonomía de envío debe habilitarse solo cuando tú lo autorices expresamente.
3. **Comunicación entre agentes.** La marca `Sí*` indica que la capacidad es necesaria para el flujo previsto, pero solo funcionará si tu instalación de Hermes ofrece y tiene configurada una herramienta o mecanismo real de comunicación entre agentes. Escribirlo en el archivo `SOUL.md` no activa por sí solo esa función.
4. **Los nombres pueden variar.** “Búsqueda web”, “Browser”, “Gestión de archivos” y las demás categorías son nombres funcionales. Las opciones exactas dependen de la versión y configuración de Hermes que tengas instalada. Habilita la herramienta disponible que corresponda a cada función.

## Resumen

- **Raúl:** investigación y prospección; sin acceso a Gmail.
- **Canel:** estrategia de contacto y preparación de mensajes; sin acceso a Gmail.
- **Fidel:** coordinación y gestión de Gmail; envío sujeto a aprobación humana al principio.
