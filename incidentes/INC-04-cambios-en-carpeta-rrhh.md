# INC-04 · Cambios en la carpeta sensible `RRHH`

| Campo | Valor |
|---|---|
| Fecha y hora | 14/12/2026, 01:03 (hora local, UTC-5) |
| Ruta monitorizada | `C:\Compartido\RRHH` |
| Archivo afectado | `nomina-prueba.txt` (archivo de prueba) |
| Equipo | DC01, donde está la carpeta |
| Origen | Provocado a propósito en el laboratorio |
| Severidad en Wazuh | Nivel 5 (alta del archivo) y nivel 7 (modificación y borrado) |
| Estado | Sin acción: archivo de prueba, ya eliminado |

## Resumen
En unos 12 segundos se creó, modificó y borró un archivo dentro de la carpeta de RRHH. El módulo de **monitoreo de integridad de archivos** (FIM) de Wazuh registró cada paso como una alerta distinta.

## Configuración
Se activó el monitoreo en el agente de DC01, que es el equipo donde reside la carpeta. En el archivo `C:\Program Files (x86)\ossec-agent\ossec.conf`, dentro de la sección `<syscheck>`, se añadió:

```xml
<directories check_all="yes" realtime="yes">C:\Compartido\RRHH</directories>
```

Después se reinició el agente (`Restart-Service -Name wazuh`). El registro del agente confirma qué opciones se aplicaron:

![El servicio está activo y el agente monitoriza la ruta en tiempo real](../docs/capturas/04-inc04-config-agente.png)

Decisiones de configuración:
- **`realtime="yes"`:** los cambios se detectan al momento, en lugar de esperar al análisis periódico.
- **Sin `report_changes`:** esta opción hace que Wazuh guarde una copia del contenido de los archivos monitorizados para mostrar qué cambió. En una carpeta de RRHH no es deseable duplicar contenido sensible, así que solo se registra **que** hubo un cambio.
- **Ruta local:** el FIM no admite rutas de red (como `\\DC01\Compartido\RRHH`), por eso se vigila la ruta local en DC01 y no desde otro equipo.

## Cómo se produjo
En DC01, PowerShell como administrador:

```powershell
cd C:\Compartido\RRHH
New-Item -Name "nomina-prueba.txt" -ItemType File | Out-Null
Add-Content -Path .\nomina-prueba.txt -Value "dato de prueba"
Remove-Item .\nomina-prueba.txt
```

## Evidencia en Wazuh
En **Threat Hunting → Events**, con el rango de tiempo en los últimos minutos:

```
agent.name:DC01 AND rule.groups:syscheck
```

![Tres alertas de integridad de archivos: alta, modificación y borrado](../docs/capturas/04-inc04-wazuh-fim.png)

| Hora | Evento FIM | Regla de Wazuh | Nivel | Etiqueta de ATT&CK de Wazuh |
|---|---|---|---|---|
| 01:03:30 | `added` | `554` · File added to the system | 5 | Ninguna |
| 01:03:37 | `modified` | `550` · Integrity checksum changed | 7 | T1565.001 |
| 01:03:42 | `deleted` | `553` · File deleted | 7 | T1070.004 y T1485 |

La ruta, en las tres, es `c:\compartido\rrhh\nomina-prueba.txt` (Wazuh la registra en minúsculas en Windows).

## Análisis
- **Qué ocurrió:** un archivo nuevo en una carpeta sensible que se modifica y se borra a los pocos segundos.
- **Qué puede decir el FIM y qué no:** detecta **qué** cambió y **cuándo**, pero no la intención. Crear, editar y borrar un archivo puede ser trabajo normal, un archivo temporal de una aplicación o, en otro contexto, la huella de un atacante.
- **Cómo distinguirlo en un caso real:**
  1. Quién lo hizo y desde qué proceso (el FIM, tal como está configurado, no lo dice).
  2. Si esa cuenta tiene permiso de escritura en la carpeta, según el modelo de permisos por rol del [laboratorio de Active Directory](https://github.com/MikeTag/active-directory-iam-lab).
  3. El horario: este cambio fue a la 01:03, fuera de la jornada.
  4. El volumen: un cambio aislado es poco, pero **muchos archivos modificados en pocos segundos** sería una señal de alarma, por ejemplo de cifrado masivo.
- **Severidad:** Wazuh asigna nivel 5 y 7. En este laboratorio se valora como baja. En producción subiría si el cambio fuera fuera de horario, afectara a muchos archivos o lo hiciera una cuenta sin permiso habitual sobre la carpeta.

## Mapeo a MITRE ATT&CK
| Cambio | Etiqueta de Wazuh | Qué describe la técnica |
|---|---|---|
| Modificación | **T1565.001** · Data Manipulation: Stored Data Manipulation (Impact) | Alterar datos guardados para afectar su integridad |
| Borrado | **T1070.004** · Indicator Removal: File Deletion | Borrar archivos para eliminar rastros de la intrusión |
| Borrado | **T1485** · Data Destruction (Impact) | Destruir datos para interrumpir la disponibilidad |

En este caso **no se asigna ninguna técnica como confirmada**. Las etiquetas describen lo que un adversario *podría* hacer con ese tipo de cambio, pero un alta, una modificación y un borrado de un archivo de prueba no equivalen a un ataque: hace falta contexto (quién, desde dónde, con qué contenido). Los identificadores y nombres se comprobaron en attack.mitre.org. En la versión actual de ATT&CK, T1070.004 aparece bajo la táctica *Stealth*, que en versiones anteriores se llamaba *Defense Evasion*.

## Respuesta
Ninguna: se trataba de un archivo de prueba, ya eliminado. En un caso real:
1. Identificar la cuenta y el proceso que hicieron el cambio.
2. Comprobar si estaba autorizado.
3. Restaurar el archivo desde una copia de seguridad si se modificó o borró sin permiso.
4. Revisar si hubo cambios similares en otras carpetas.

## Observaciones
- **No se sabe quién:** con la configuración en tiempo real, las alertas no incluyen la cuenta que hizo el cambio. Para obtenerla existe el modo `whodata`, que añade esa información.
- **Orden y tiempos:** las tres alertas coinciden con las órdenes ejecutadas, con unos segundos entre cada una.

## Mejoras posibles
- Activar `whodata` para registrar la cuenta y el proceso de cada cambio.
- Extender el monitoreo a otras carpetas sensibles.
- Una regla que alerte cuando se modifiquen muchos archivos en pocos segundos.
