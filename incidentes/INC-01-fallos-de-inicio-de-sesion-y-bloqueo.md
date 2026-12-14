# INC-01 · Fallos de inicio de sesión y bloqueo de cuenta

| Campo | Valor |
|---|---|
| Fecha y hora | 13/12/2026, 13:54 (hora local, UTC-5) |
| Cuenta afectada | `LAB\aperez` (Ana Pérez, Ventas) |
| Equipos | PC01 (origen de los intentos) y DC01 (registro del bloqueo) |
| Origen | Provocado a propósito en el laboratorio |
| Severidad en Wazuh | Nivel 5 (cada fallo) y nivel 9 (bloqueo de cuenta) |
| Estado | Resuelto: cuenta desbloqueada |

## Resumen
Se produjeron cinco intentos fallidos de inicio de sesión con la cuenta `aperez` en pocos segundos, desde la pantalla de acceso de PC01. La política de bloqueo del dominio bloqueó la cuenta, y Wazuh registró tanto los fallos (en PC01) como el bloqueo (en DC01).

## Cronología
| Hora | Equipo | Qué ocurrió | Regla de Wazuh |
|---|---|---|---|
| 13:54:02 a 13:54:13 | PC01 | Cinco fallos de inicio de sesión de `aperez` en unos 11 segundos | `60122` · Logon Failure - Unknown user or bad password · nivel 5 |
| 13:54:13 | DC01 | La cuenta se bloquea tras los intentos fallidos | `60115` · User account locked out (multiple login errors) · nivel 9 |
| Después | PC01 y DC01 | El usuario ve el aviso de bloqueo; se confirma el estado de la cuenta y se desbloquea | |

## Cómo se produjo y se comprobó
**Línea base:** antes del evento, PC01 ya enviaba eventos normales (inicios y cierres de sesión, errores de sistema), unos 500 en 24 horas. Sirve como referencia de lo que es habitual.

![Línea base: eventos normales de PC01](../docs/capturas/04-linea-base-pc01.png)

**Intentos fallidos:** en la pantalla de inicio de sesión de PC01 se escribió varias veces una contraseña incorrecta para `LAB\aperez`. Windows primero retrasa los intentos:

![PC01: credenciales no válidas, retrasando el siguiente intento](../docs/capturas/04-pc01-credenciales-no-validas.png)

**Bloqueo:** al quinto fallo la cuenta queda bloqueada, como define la política de contraseñas del dominio (5 intentos, 15 minutos).

![PC01: la cuenta está bloqueada](../docs/capturas/04-pc01-aviso-bloqueo.png)

```powershell
Get-ADUser aperez -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt | Select-Object Name, LockedOut, BadLogonCount, LastBadPasswordAttempt
```

![DC01: la cuenta aperez figura bloqueada tras 5 intentos](../docs/capturas/04-dc01-cuenta-bloqueada.png)

## Evidencia en Wazuh
En **Threat Hunting → Events**, la búsqueda de los fallos en PC01 muestra cinco alertas seguidas de la regla `60122`:

```
agent.name:PC01 AND data.win.system.eventID:4625
```

![Cinco fallos de inicio de sesión de PC01 en pocos segundos](../docs/capturas/04-wazuh-fallos-pc01.png)

El bloqueo se registra en el controlador de dominio. La búsqueda en DC01 devuelve un único resultado:

```
agent.name:DC01 AND data.win.system.eventID:(4740 OR 4771 OR 4776)
```

![Alerta de bloqueo de cuenta en DC01](../docs/capturas/04-wazuh-bloqueo-dc01.png)

### Detalle de uno de los fallos (evento 4625)
![Detalle del evento, parte 1](../docs/capturas/04-wazuh-detalle-1.png)
![Detalle del evento, parte 2](../docs/capturas/04-wazuh-detalle-2.png)
![Detalle del evento, parte 3](../docs/capturas/04-wazuh-detalle-3.png)
![Detalle del evento, parte 4: etiquetas MITRE y cumplimiento](../docs/capturas/04-wazuh-detalle-4.png)

| Campo | Valor | Qué significa |
|---|---|---|
| Cuenta objetivo | `aperez` (dominio `LAB`) | Quién intentaba entrar |
| Tipo de inicio de sesión | `2` | Interactivo: alguien escribió la clave en el equipo |
| Equipo | `DESKTOP-R4O8O4K` (agente PC01) | Dónde ocurrió el intento |
| Dirección IP | `127.0.0.1` | Intento local; no vino por red |
| Proceso | `svchost.exe` (`User32`) | Componente de Windows que gestiona el inicio de sesión |
| Estado / subestado | `0xc000006d` / `0xc000006a` | Fallo de autenticación; el usuario existe pero la contraseña es incorrecta |
| Cuenta que informa | `DESKTOP-R4O8O4K$` | La cuenta del propio equipo, habitual en este evento |

## Análisis
- **Qué ocurrió:** cinco contraseñas incorrectas seguidas para una misma cuenta válida, en pocos segundos, desde el teclado del equipo.
- **Qué podría ser:** un usuario que olvidó su clave, o alguien probando contraseñas. En este caso fue provocado a propósito.
- **Cómo distinguirlo en un caso real:** (1) la hora y la frecuencia, (2) si el intento viene del propio equipo o de la red (aquí es local), (3) si afecta a una sola cuenta o a muchas, y (4) sobre todo, si **tras los fallos hay un inicio de sesión correcto** (evento `4624`) de esa cuenta, lo que indicaría que alguien acertó la contraseña.
- **Severidad:** Wazuh asigna nivel 5 a cada fallo y nivel 9 al bloqueo. En este laboratorio se valora como baja. En producción subiría si el origen fuera remoto, si hubiera varias cuentas afectadas o si apareciera un acceso correcto posterior.

## Mapeo a MITRE ATT&CK
| Origen | Táctica | Técnica |
|---|---|---|
| Etiqueta de Wazuh (visible en el detalle del evento) | Impact | **T1531** · Account Access Removal |
| Criterio del analista | Credential Access | **T1110.001** · Brute Force: Password Guessing (sub-técnica de T1110, Brute Force) |

Se conservan las dos. La etiqueta de Wazuh sirve para dar trazabilidad a la regla, pero T1531 habla de un adversario que **quita el acceso** a una cuenta. Lo que se observó fue otra cosa: **intentos repetidos de adivinar una contraseña**, que es lo que describe T1110.001. El bloqueo de la cuenta fue la consecuencia de la política del dominio, no una acción del atacante. Los identificadores y nombres se comprobaron en attack.mitre.org.

## Respuesta
1. **Contención automática:** la política de bloqueo del dominio bloqueó la cuenta tras 5 intentos.
2. **Verificación:** `Get-ADUser` confirma `LockedOut : True` y `BadLogonCount : 5`.
3. **Recuperación:** se desbloqueó la cuenta.

```powershell
Unlock-ADAccount -Identity aperez
Get-ADUser aperez -Properties LockedOut | Select-Object Name, LockedOut
```

![Cuenta desbloqueada: LockedOut False](../docs/capturas/04-dc01-desbloqueo.png)

En un caso real, antes de desbloquear habría que confirmar con la persona que fue ella, restablecer la contraseña si hubiera dudas y buscar inicios de sesión correctos posteriores de esa cuenta en otros equipos.

## Observaciones
- **Relojes:** el evento registra la hora `18:54:21` UTC (13:54:21 local), mientras que la alerta del servidor marca las `13:54:13`. Unos segundos de diferencia entre PC01 y WAZUH01 indican que sus relojes no coinciden del todo: otra razón para mantenerlos sincronizados (ver la [fase 1](../docs/01-maquina-virtual.md)).
- **Dónde se ve cada cosa:** los fallos aparecen en el equipo donde se escribe la clave (PC01) y el bloqueo en el controlador de dominio (DC01). Un analista tiene que mirar ambos.

## Mejoras posibles
- Una alerta por correo o una regla que escale cuando un mismo usuario acumula fallos.
- Comprobar siempre si hubo un inicio de sesión correcto tras una racha de fallos.
