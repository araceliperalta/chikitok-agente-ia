# Módulo 2 · Orquestación multi-agente (Manager-Worker)

| Archivo | Workflow en n8n | Rol |
|---|---|---|
| `manager_modulo2_peralta_araceli.json` | ChikiTok – Manager M2: Orquestador multi-agente | Recibe el mensaje, clasifica la intención (AGENDA / APORTE / HUMANO) y delega. |
| `worker1_agenda_modulo2_peralta_araceli.json` | ChikiTok – Worker 1: Agenda (sub-workflow) | Agente del Módulo 1 encapsulado: busca en la agenda y redacta la recomendación. |
| `worker2_aportes_modulo2_peralta_araceli.json` | ChikiTok – Worker 2: Aportes (sub-workflow) | Registra en Google Sheets un evento que comparte un usuario. |

**Contrato de salida de todos los Workers:** `{ "status": "success" | "error", "worker": "...", "data": { "respuesta": "...", ... }, "message": "..." }`

Para importar: importa primero los dos Workers, copia sus IDs nuevos y selecciónalos en los nodos *Execute Workflow* del Manager. Las credenciales y el ID de la hoja se reemplazaron por marcadores.
