# INC-03 · Usuario agregado a un grupo privilegiado

| Campo | Valor |
|---|---|
| Fecha y hora | 13/12/2026, entre las 19:37 y las 19:38 (hora local, UTC-5) |
| Grupo afectado | `Admins. del dominio` (Domain Admins) |
| Cuenta agregada | `uprueba` (Usuario Prueba), creada en el [INC-02](INC-02-alta-de-cuenta-nueva.md) |
| Quién hizo el cambio | `Administrador` (cuenta integrada del dominio) |
| Equipo | DC01 |
| Origen | Provocado a propósito en el laboratorio |
| Severidad en Wazuh | Nivel 12 (alta) |
| Estado | Resuelto: la cuenta se quitó del grupo |

## Resumen
Una cuenta de usuario normal se agregó al grupo de administradores del dominio y, algo menos de un minuto después, se quitó. Wazuh generó una alerta de nivel 12 en cada cambio. Es la alerta de mayor severidad de este laboratorio.

## Por qué es grave
`Admins. del dominio` es el grupo con control total sobre el dominio: sus miembros pueden leer y modificar casi todo. Quien consigue entrar en él, por lo general, ha conseguido el control completo de la red.

## Cómo se produjo
En DC01, PowerShell como administrador. Primero se agregó la cuenta y se comprobó la lista de miembros:

```powershell
Add-ADGroupMember -Identity "Admins. del dominio" -Members uprueba
Get-ADGroupMember "Admins. del dominio" | Select-Object Name, SamAccountName
```

![uprueba aparece como miembro del grupo de administradores del dominio](../docs/capturas/04-inc03-grupo-agregado.png)

Después se revirtió el cambio y se volvió a comprobar:

```powershell
Remove-ADGroupMember -Identity "Admins. del dominio" -Members uprueba -Confirm:$false
Get-ADGroupMember "Admins. del dominio" | Select-Object Name, SamAccountName
```

![El grupo vuelve a tener solo a Administrador](../docs/capturas/04-inc03-grupo-revertido.png)

## Evidencia en Wazuh
En **Threat Hunting → Events**, con el rango de tiempo en los últimos minutos:

```
agent.name:DC01 AND data.win.system.eventID:(4728 OR 4729 OR 4732 OR 4733 OR 4756 OR 4757)
```

![Dos alertas de nivel 12 por cambios en Domain Admins](../docs/capturas/04-inc03-wazuh-grupo.png)

| Hora | Evento de Windows | Regla de Wazuh | Qué significa |
|---|---|---|---|
| 19:37:47 | `4728` | `60159` · Domain Admins Group Changed · nivel 12 | Se agregó un miembro al grupo |
| 19:38:40 | `4729` | `60159` · Domain Admins Group Changed · nivel 12 | Se quitó un miembro del grupo |

Las dos alertas tienen como cuenta que actúa a `Administrador` y como grupo afectado `Admins. del dominio`.

## Análisis
- **Qué ocurrió:** la cuenta `uprueba` tuvo privilegios de administrador del dominio durante unos 53 segundos, según la hora de las dos alertas.
- **Una misma regla para las dos acciones:** Wazuh usa la regla `60159` tanto al agregar como al quitar a un miembro. La descripción es la misma, y lo que las distingue es el número de evento de Windows: `4728` es una alta y `4729` es una baja. Al revisar una alerta hay que mirar ese dato y no solo su descripción.
- **El miembro afectado:** la vista de la captura muestra el grupo y quién hizo el cambio, pero no el miembro. Lo confirman las listas de PowerShell, que muestran a `uprueba` dentro del grupo y después fuera de él. Para verlo en Wazuh bastaría con añadir una columna con el campo del miembro del evento.
- **La cadena completa:** el [INC-02](INC-02-alta-de-cuenta-nueva.md) (cuenta nueva, 19:21) y este incidente (cuenta en `Admins. del dominio`, 19:37) forman una secuencia: **una cuenta recién creada que se hace administradora del dominio**. Cada evento por separado puede ser normal; juntos son lo que un SOC buscaría como posible persistencia o escalada de privilegios.
- **Severidad:** Wazuh asigna nivel 12, en la banda alta del panel (12 a 14). Aquí se valora como alta, porque cualquier cambio en este grupo lo es, aunque haya sido planificado. En producción se trataría como crítica si nadie lo hubiera pedido.

## Mapeo a MITRE ATT&CK
| Origen | Táctica | Técnica |
|---|---|---|
| Etiqueta de Wazuh (consultada en el panel) | Privilege Escalation (y evasión de defensas, según la versión de ATT&CK) | **T1484** · Domain or Tenant Policy Modification |
| Criterio del analista | Persistence y Privilege Escalation | **T1098** · Account Manipulation |
| En cadena con el [INC-02](INC-02-alta-de-cuenta-nueva.md) | Persistence | **T1136.002** · Create Account: Domain Account |

Wazuh etiqueta la regla con T1484, que trata de modificar la **política** de un dominio (por ejemplo, objetos de directiva de grupo o relaciones de confianza). Agregar una cuenta a un grupo de administradores se describe mejor como T1098, que cubre los cambios en cuentas o en grupos de permisos para mantener o ampliar el acceso. Por eso la [regla personalizada](../docs/06-regla-personalizada.md) de este laboratorio usa T1098. La etiqueta de Wazuh se comprobó en el panel y no se incluye captura. Los identificadores y nombres se comprobaron en attack.mitre.org.

## Respuesta
1. **Contención:** se quitó a `uprueba` del grupo con `Remove-ADGroupMember`.
2. **Verificación:** `Get-ADGroupMember` confirma que solo queda `Administrador`.
3. **Qué haría falta en un caso real:**
   - Confirmar con el responsable si el cambio estaba autorizado.
   - Revisar qué hizo la cuenta durante el tiempo que fue privilegiada (inicios de sesión y uso de privilegios).
   - Restablecer sus credenciales o deshabilitarla si hay dudas.
   - Revisar quién tiene permiso para modificar el grupo.

## Observaciones
- Se repite que el cambio lo hizo la cuenta integrada `Administrador`. Con cuentas administrativas con nombre, la alerta diría directamente qué persona lo hizo.
- Es el único evento de este laboratorio con nivel 12 y el primero que justificaría una notificación inmediata.

## Mejoras posibles
- Una alerta por correo para cualquier cambio en `Admins. del dominio`.
- Una regla de correlación: cuenta creada y agregada a un grupo privilegiado en menos de, por ejemplo, 24 horas.
- Añadir al panel una columna con el miembro afectado.
