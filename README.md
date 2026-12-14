# Wazuh AD Detection Lab: detección de eventos de identidad en Active Directory

Laboratorio local que incorpora un SIEM (Wazuh) a un dominio de Active Directory para detectar eventos de identidad, como fallos de inicio de sesión, cuentas nuevas y cambios en grupos privilegiados, y documentarlos como incidentes. Está documentado paso a paso para que cualquiera pueda repetirlo.

![Wazuh](https://img.shields.io/badge/Wazuh-4.14-0078D4?style=flat)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu%20Server-26.04-E95420?style=flat)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Windows%20Server-0078D4?style=flat)
![VirtualBox](https://img.shields.io/badge/VirtualBox-laboratorio%20local-183A61?style=flat)
![Estado](https://img.shields.io/badge/estado-completado-2EA043?style=flat)

## Resumen del laboratorio
| Fase | Qué hago | Qué demuestra | Estado | Detalle |
|---|---|---|---|---|
| 1 | Máquina virtual del servidor, con red interna y reloj sincronizado | Preparación de un entorno de monitoreo | ✅ | [Fase 1](docs/01-maquina-virtual.md) |
| 2 | Instalación de Wazuh (todo en uno) y diagnóstico de un fallo de disco | Despliegue de un SIEM y resolución de problemas | ✅ | [Fase 2](docs/02-instalacion-wazuh.md) |
| 3 | Panel de Wazuh y agentes en DC01 y PC01 | Recolección de registros de endpoints | ✅ | [Fase 3](docs/03-agentes.md) |
| 4 | Provocar eventos de identidad y revisarlos en el panel | Uso básico de un SIEM y triage de alertas | ✅ | [Fase 4](docs/04-deteccion-eventos.md) |
| 5 | Un informe de incidente por evento, con técnica de ATT&CK | Documentación de incidentes | ✅ | [`incidentes/`](incidentes/) |
| 6 | Una regla personalizada de Wazuh: sube la severidad de los cambios en `Admins. del dominio` hechos con la cuenta integrada | Ingeniería de detección básica | ✅ | [Fase 6](docs/06-regla-personalizada.md) |

## Índice
- [Resumen del laboratorio](#resumen-del-laboratorio)
- [Objetivo](#objetivo)
- [Arquitectura](#arquitectura)
- [Eventos que se van a detectar](#eventos-que-se-van-a-detectar)
- [Requisitos](#requisitos)
- [Guía paso a paso](#guía-paso-a-paso)
- [Resultados](#resultados)
- [Lo que aprendí](#lo-que-aprendí)
- [Limitaciones](#limitaciones)
- [Próximos pasos](#próximos-pasos)
- [Nota sobre el uso de IA](#nota-sobre-el-uso-de-ia)
- [Autor](#autor)

## Objetivo
Pasar del lado de la administración de identidades (el laboratorio de [Active Directory](https://github.com/MikeTag/active-directory-iam-lab)) al lado de la **detección**: recoger los registros de los equipos del dominio en un SIEM, ver las alertas que generan acciones sobre las identidades y documentar cada una como un mini informe de incidente.

## Arquitectura
```mermaid
flowchart LR
  subgraph VirtualBox
    W["WAZUH01 · Ubuntu Server<br/>Wazuh 4.14 (todo en uno)<br/>192.168.10.30"]
    D["DC01 · Windows Server<br/>192.168.10.10"]
    P["PC01 · Windows 11<br/>192.168.10.20"]
  end
  D -->|"agente"| W
  P -->|"agente"| W
  W -->|"NAT"| Internet
```

| Elemento | Valor |
|---|---|
| Dominio | `lab.local` |
| Servidor de monitoreo | WAZUH01 (192.168.10.30) |
| Controlador de dominio | DC01 (192.168.10.10) |
| Cliente | PC01 (192.168.10.20) |
| Red interna | `labnet` (192.168.10.0/24) |

## Eventos que se van a detectar
| # | Evento | Qué hago en el laboratorio | Informe |
|---|---|---|---|
| 1 | Fallos de inicio de sesión y bloqueo de cuenta | Escribir mal la contraseña de un usuario de prueba hasta que la política de bloqueo lo bloquee | ✅ [INC-01](incidentes/INC-01-fallos-de-inicio-de-sesion-y-bloqueo.md) |
| 2 | Alta de una cuenta nueva | Crear un usuario en Active Directory | ✅ [INC-02](incidentes/INC-02-alta-de-cuenta-nueva.md) |
| 3 | Usuario agregado a un grupo privilegiado | Agregar un usuario de prueba a un grupo de administración y revertirlo | ✅ [INC-03](incidentes/INC-03-usuario-agregado-a-grupo-privilegiado.md) |
| 4 | Cambios en una carpeta sensible | Modificar archivos de la carpeta `RRHH` con monitoreo de integridad de archivos | ✅ [INC-04](incidentes/INC-04-cambios-en-carpeta-rrhh.md) |

## Requisitos
- Laboratorio de Active Directory funcionando (DC01 y PC01).
- VirtualBox y unos 16 GB de RAM libres para las tres máquinas.
- ISO de Ubuntu Server.

## Guía paso a paso
1. [Máquina virtual WAZUH01](docs/01-maquina-virtual.md)
2. [Instalación de Wazuh](docs/02-instalacion-wazuh.md)
3. [Agentes en DC01 y PC01](docs/03-agentes.md)
4. [Detección de eventos de identidad](docs/04-deteccion-eventos.md)
5. Informes de incidente: ver [`incidentes/`](incidentes/)
6. [Regla personalizada](docs/06-regla-personalizada.md)

## Resultados
Los informes de incidente se guardan en [`incidentes/`](incidentes/):

- [INC-01 · Fallos de inicio de sesión y bloqueo de cuenta](incidentes/INC-01-fallos-de-inicio-de-sesion-y-bloqueo.md)
- [INC-02 · Alta de una cuenta nueva en el dominio](incidentes/INC-02-alta-de-cuenta-nueva.md)
- [INC-03 · Usuario agregado a un grupo privilegiado](incidentes/INC-03-usuario-agregado-a-grupo-privilegiado.md)
- [INC-04 · Cambios en la carpeta sensible RRHH](incidentes/INC-04-cambios-en-carpeta-rrhh.md)

- [Regla personalizada 100100](docs/06-regla-personalizada.md): sube a nivel 14 los cambios en `Admins. del dominio` hechos con la cuenta integrada.


## Lo que aprendí
- Aprendí a instalar Ubuntu Server y Wazuh.
- Aprendí a abrir el panel de Wazuh y a crear agentes en los equipos del dominio.
- Aprendí a revisar los diferentes registros en el panel.
- Aprendí a crear una regla personalizada que muestra un evento con su nuevo ID, su nivel y otros datos que ayudan a entender mejor la situación.

## Limitaciones
- Es un laboratorio con usuarios y datos ficticios, no un entorno de producción.
- Los eventos se provocan a mano, no se simulan ataques reales.
- Usa un solo servidor Wazuh con todos los componentes, sin alta disponibilidad.
- Solo hay **una** regla personalizada, para un único evento. Las demás alertas usan las reglas que trae Wazuh.
- El monitoreo de la carpeta `RRHH` no registra quién hace cada cambio.

## Próximos pasos
- Ampliar las reglas personalizadas a los demás eventos (altas de cuentas, bloqueos y cambios en `RRHH`).
- Escribir una regla de correlación: cuenta creada y agregada a un grupo privilegiado en poco tiempo.
- Activar `whodata` en el monitoreo de `RRHH` para saber quién hizo cada cambio.
- Probar el monitoreo de integridad en otras carpetas del dominio.

## Nota sobre el uso de IA
Usé IA como apoyo para aprender, resolver dudas y documentar. Ejecuté y verifiqué cada paso en mi propio laboratorio.

## Autor
**Michael Lopez Arenas** · Estudiante de Ingeniería de Sistemas · [LinkedIn](https://www.linkedin.com/in/michael-felipe-lopez/)
