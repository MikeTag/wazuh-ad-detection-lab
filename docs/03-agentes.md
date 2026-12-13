# 03 · Agentes en DC01 y PC01

## Objetivo
Conectar los dos equipos del dominio al servidor Wazuh para que envíen sus eventos de seguridad. Un **agente** es un programa que se instala en cada equipo, lee sus registros y los envía al servidor, que los analiza y genera alertas. Por defecto, el agente se registra en el servidor por el puerto 1515 y envía los eventos por el 1514, ambos dentro de la red interna `labnet`.

## Estado inicial
El panel responde en `https://192.168.10.30` y todavía no tiene ningún agente registrado:

![Panel de Wazuh sin agentes](capturas/03-panel-sin-agentes.png)

Las alertas que aparecen (de nivel medio y bajo) corresponden al propio servidor Wazuh, no a los equipos del dominio.

## Agente en DC01
DC01 tiene salida a internet por su adaptador NAT, así que puede descargar el instalador directamente. El asistente **Deploy new agent** del panel prepara los comandos:

![Asistente: paquete de Windows y dirección del servidor](capturas/03-asistente-paquete-servidor.png)

![Asistente: nombre del agente DC01](capturas/03-asistente-nombre-agente.png)

Los comandos se ejecutaron en PowerShell como administrador. El primero descarga e instala el agente indicando el servidor y el nombre; el segundo inicia el servicio:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.10.30' WAZUH_AGENT_NAME='DC01'
NET START Wazuh
```

![PowerShell en DC01: el servicio de Wazuh se inició correctamente](capturas/03-dc01-powershell.png)

En el panel, DC01 aparece como agente activo:

![Panel con un agente activo](capturas/03-panel-un-agente.png)

## Agente en PC01
PC01 solo está conectado a la red interna `labnet` y **no tiene internet**, por lo que no puede descargar el instalador desde la web. El agente no lo necesita para funcionar, solo para instalarse: se comunica únicamente con WAZUH01 dentro de `labnet`.

**Solución:** WAZUH01, que sí tiene internet por su adaptador NAT, descarga el instalador y lo publica en la red interna con un servidor web temporal. Se usó una carpeta dedicada que solo contiene el instalador, para no exponer otros archivos del servidor:

```bash
mkdir ~/pub && cd ~/pub
curl -O https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi
python3 -m http.server 8000
```

![Servidor web temporal en WAZUH01](capturas/03-servidor-web-temporal.png)

Desde PC01, en PowerShell como administrador, se descargó el instalador de WAZUH01 y se instaló el agente:

```powershell
Invoke-WebRequest -Uri http://192.168.10.30:8000/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent.msi
msiexec.exe /i $env:tmp\wazuh-agent.msi /q WAZUH_MANAGER='192.168.10.30' WAZUH_AGENT_NAME='PC01'
NET START Wazuh
```

![PowerShell en PC01: descarga, instalación e inicio del servicio](capturas/03-pc01-powershell.png)

## Verificación
Los dos agentes aparecen activos en el panel, con la misma versión que el servidor:

![Panel con DC01 y PC01 activos](capturas/03-panel-dos-agentes.png)

| ID | Nombre | IP | Sistema operativo | Versión | Estado |
|---|---|---|---|---|---|
| 001 | DC01 | 192.168.10.10 | Windows Server 2025 Standard Evaluation | 4.14.11 | active |
| 002 | PC01 | 192.168.10.20 | Windows 11 Enterprise Evaluation | 4.14.11 | active |

*El nombre del agente `PC01` se definió con `WAZUH_AGENT_NAME`, y es el nombre de la máquina virtual en VirtualBox. Dentro de Windows, el equipo se llama `DESKTOP-R4O8O4K`. No afecta al laboratorio, pero conviene tenerlo presente al leer los registros.*

## Problemas encontrados

### WAZUH01 se volvió lento al conectar los agentes
**Síntoma:** el servidor se trababa y aparecían mensajes del kernel sobre `rcu` (señal de que la CPU estaba saturada).

**Diagnóstico:** `free -h` y `uptime`.

![Memoria y carga de WAZUH01](capturas/03-wazuh01-carga.png)

La memoria no era el cuello de botella (4,4 GB disponibles y casi sin `swap`), pero la carga era alta: 6,45 de media en 5 minutos con 4 CPU. Es habitual durante el arranque del indexador y la primera exploración de vulnerabilidades.

**Solución:** como el equipo anfitrión tiene 32 GB de RAM, se amplió la VM de 8 GB y 4 CPU a **12 GB y 6 CPU**, sin pasar de ahí para dejar procesadores a DC01 y PC01.

![Recursos de WAZUH01 tras el ajuste](capturas/03-wazuh01-recursos.png)

**Lección:** al sumar agentes, el servidor consume más CPU. Conviene dimensionar la máquina de monitoreo con holgura, y esperar unos minutos tras arrancarla antes de empezar a trabajar.

## Aprendizajes
- Un agente solo necesita acceso de red al servidor; el acceso a internet es necesario únicamente para descargar el instalador.
- Un equipo aislado se puede abastecer desde otra máquina de la red con un servidor web temporal.
- Un SIEM concentra el trabajo en el servidor: hay que dimensionarlo con margen.
