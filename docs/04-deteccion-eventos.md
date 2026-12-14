# 04 · Detección de eventos de identidad

## Objetivo
Provocar a propósito acciones sobre las identidades del dominio, comprobar qué alertas genera Wazuh y documentar cada una como un informe de incidente.

## Método
1. **Línea base:** ver cómo es un equipo sin incidentes antes de provocar nada.
2. **Provocar el evento**, anotando la hora.
3. **Buscar el evento** en *Threat Hunting → Events*, con una consulta acotada a la hora y al equipo.
4. **Abrir el detalle** del evento para leer sus campos.
5. **Responder** (si corresponde) y **documentar** en `incidentes/`.

## Eventos
| # | Evento | Estado | Informe |
|---|---|---|---|
| 1 | Fallos de inicio de sesión y bloqueo de cuenta | ✅ | [INC-01](../incidentes/INC-01-fallos-de-inicio-de-sesion-y-bloqueo.md) |
| 2 | Alta de una cuenta nueva | ✅ | [INC-02](../incidentes/INC-02-alta-de-cuenta-nueva.md) |
| 3 | Usuario agregado a un grupo privilegiado | ✅ | [INC-03](../incidentes/INC-03-usuario-agregado-a-grupo-privilegiado.md) |
| 4 | Cambios en una carpeta sensible | ✅ | [INC-04](../incidentes/INC-04-cambios-en-carpeta-rrhh.md) |

## Consultas usadas en Wazuh
| Para ver | Consulta |
|---|---|
| Fallos de inicio de sesión en PC01 | `agent.name:PC01 AND data.win.system.eventID:4625` |
| Bloqueo de cuenta en DC01 | `agent.name:DC01 AND data.win.system.eventID:(4740 OR 4771 OR 4776)` |
| Alta de cuenta en DC01 | `agent.name:DC01 AND data.win.system.eventID:(4720 OR 4722 OR 4724 OR 4738)` |
| Cambios en grupos privilegiados en DC01 | `agent.name:DC01 AND data.win.system.eventID:(4728 OR 4729 OR 4732 OR 4733 OR 4756 OR 4757)` |
| Cambios de integridad de archivos en DC01 | `agent.name:DC01 AND rule.groups:syscheck` |

## Qué aprendí del primer evento
- Un solo hecho deja huellas en **dos equipos**: los fallos en el que se teclea la clave y el bloqueo en el controlador de dominio.
- El detalle del evento (tipo de inicio de sesión, estado, origen) permite distinguir un olvido de un intento sospechoso.
- Una sola acción puede generar **varios eventos**: crear una cuenta produjo cuatro alertas en el mismo segundo (creación, habilitación y dos cambios de atributos).
- Añadir columnas (regla, nivel, evento, cuenta que actúa y cuenta afectada) permite leer el incidente en una sola vista, sin abrir cada evento.
- El monitoreo de integridad de archivos dice **qué** cambió y **cuándo**, pero no **quién**, salvo que se active `whodata`.
- Los eventos se leen **en cadena**: una cuenta nueva (INC-02) que pasa a `Admins. del dominio` (INC-03) cuenta una historia que cada alerta por separado no cuenta.
- La misma regla puede cubrir una alta y una baja: lo que las distingue es el número del evento de Windows.
- Wazuh etiqueta las reglas con técnicas de ATT&CK, pero esa etiqueta hay que revisarla: no siempre describe mejor lo que se ve. En los informes se registran las dos: la etiqueta de la regla y la técnica que mejor describe la conducta.
