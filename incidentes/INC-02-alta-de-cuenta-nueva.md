# INC-02 · Alta de una cuenta nueva en el dominio

| Campo | Valor |
|---|---|
| Fecha y hora | 13/12/2026, 19:21 (hora local, UTC-5) |
| Cuenta creada | `uprueba` (Usuario Prueba), en la OU `TI` |
| Quién la creó | `Administrador` (cuenta integrada del dominio) |
| Equipo | DC01 |
| Origen | Provocado a propósito en el laboratorio |
| Severidad en Wazuh | Nivel 8 en los cuatro eventos |
| Estado | Cuenta de prueba, se reutiliza en el evento 3 |

## Resumen
Se creó una cuenta de usuario nueva desde PowerShell en el controlador de dominio. Wazuh registró en el mismo segundo cuatro eventos relacionados: la creación de la cuenta, su habilitación y dos cambios de atributos.

## Cómo se produjo
En DC01, PowerShell como administrador:

```powershell
New-ADUser -Name "Usuario Prueba" -SamAccountName uprueba -AccountPassword (Read-Host -AsSecureString "Clave de laboratorio") -Enabled $true -Path "OU=TI,OU=Empresa,DC=lab,DC=local"
Get-ADUser uprueba | Select-Object Name, SamAccountName, Enabled
```

![Creación del usuario y comprobación en PowerShell](../docs/capturas/04-inc02-alta-powershell.png)

La contraseña se escribió en un campo protegido, sin mostrarse, y cumple la política del dominio. La cuenta quedó habilitada.

## Evidencia en Wazuh
En **Threat Hunting → Events**, con el rango de tiempo en los últimos minutos:

```
agent.name:DC01 AND data.win.system.eventID:(4720 OR 4722 OR 4724 OR 4738)
```

Se añadieron como columnas la regla, el nivel, el identificador del evento de Windows, la cuenta que ejecuta la acción (`subjectUserName`) y la cuenta afectada (`targetUserName`):

![Cuatro alertas del alta de la cuenta en DC01](../docs/capturas/04-inc02-wazuh-alta.png)

| Evento de Windows | Regla de Wazuh | Qué significa |
|---|---|---|
| `4720` | `60109` · User account enabled or created · nivel 8 | Se creó la cuenta |
| `4722` | `60109` · User account enabled or created · nivel 8 | La cuenta se habilitó |
| `4738` (dos veces) | `60110` · User account changed · nivel 8 | Se modificaron atributos de la cuenta |

En las cuatro alertas, la cuenta que ejecuta la acción es `Administrador` y la cuenta afectada es `uprueba`.

## Análisis
- **Qué ocurrió:** una sola orden generó **varios eventos**. Crear una cuenta no es un único registro: la creación, la habilitación y los ajustes de atributos aparecen por separado, en el mismo segundo.
- **Por qué importa:** una cuenta nueva puede ser una actividad normal de administración, pero también una forma de que un atacante **mantenga el acceso** al dominio.
- **Cómo distinguirlo en un caso real:**
  1. Quién la creó y desde qué equipo: aquí fue la cuenta integrada `Administrador`, en el controlador de dominio.
  2. Si había una solicitud o un cambio aprobado que lo justificara.
  3. Si el nombre y la OU son los esperados.
  4. Si la cuenta se **añade enseguida a un grupo privilegiado** o se usa para iniciar sesión (evento 3 de este laboratorio).
- **Severidad:** Wazuh asigna nivel 8, dentro de la banda media del panel (7 a 11). Aquí se valora como baja, porque fue una acción planificada. En producción subiría si la hizo una cuenta inesperada, fuera de horario o si la cuenta se convierte en privilegiada.

## Mapeo a MITRE ATT&CK
| Origen | Táctica | Técnica |
|---|---|---|
| Etiqueta de Wazuh (consultada en el panel) | Persistence y Privilege Escalation | **T1098** · Account Manipulation |
| Criterio del analista | Persistence | **T1136.002** · Create Account: Domain Account |

La etiqueta de Wazuh, T1098, cubre las modificaciones de una cuenta, y encaja con los dos cambios de atributos (`4738`) de este caso. La **creación** de la cuenta se describe con más precisión como T1136.002: un adversario que crea una cuenta de dominio para mantener el acceso. Aquí la acción fue legítima y de laboratorio, pero es la conducta que este evento permite vigilar. La etiqueta de Wazuh se comprobó en el panel y no se incluye captura. Los identificadores y nombres se comprobaron en attack.mitre.org.

## Respuesta
Al tratarse de una prueba, no se contiene. En un caso real: confirmar con el responsable que la cuenta estaba autorizada, deshabilitarla si no, y revisar qué hizo después de crearse.

## Observaciones
- **Cuenta integrada:** la alta la hizo `Administrador`, la cuenta integrada. En producción conviene que cada administrador use una cuenta nombrada y reservar la integrada para emergencias, de modo que cada acción sea atribuible a una persona.
- **Contraseña:** la consulta también incluía el evento `4724` (restablecimiento de contraseña), que no apareció. La clave se asignó al crear la cuenta, y no como un restablecimiento posterior.

## Mejoras posibles
- Una alerta específica para altas de cuentas fuera del horario laboral.
- Correlacionar el alta con un cambio de grupo en pocos minutos.
