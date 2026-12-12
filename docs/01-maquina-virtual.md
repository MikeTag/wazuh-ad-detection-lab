# 01 · Máquina virtual WAZUH01

## Objetivo
Preparar el servidor que recibirá y analizará los registros de los equipos del laboratorio de Active Directory.

## Diseño
| Campo | Valor |
|---|---|
| Nombre | WAZUH01 |
| Sistema operativo | Ubuntu Server 26.04.1 |
| Memoria | 8192 MB |
| Procesadores | 4 |
| Disco | 50 GB |
| Adaptador 1 | NAT (salida a internet para descargar paquetes) |
| Adaptador 2 | Red interna `labnet`, IP fija `192.168.10.30`, sin puerta de enlace ni DNS |

La guía rápida de Wazuh 4.14 recomienda como mínimo 4 vCPU, 8 GiB de RAM y 50 GB de disco para hasta 25 agentes.

La red `labnet` solo sirve para comunicarse con DC01 y PC01; la salida a internet va por el adaptador NAT. No se configuró puerta de enlace ni DNS en `labnet` para no repetir el problema de las dos direcciones registradas en el DNS del [laboratorio de Active Directory](https://github.com/MikeTag/active-directory-iam-lab).

![Memoria y procesadores de WAZUH01](capturas/01-vm-sistema.png)

![Adaptadores de red de WAZUH01](capturas/01-vm-red.png)

## Verificación
Tras instalar el sistema se comprobó la red, la conectividad con DC01 y el reloj:

```bash
ip -br a
ping -c 3 192.168.10.10
timedatectl status
```

![IPs, ping a DC01 y reloj sincronizado](capturas/01-red-y-reloj-ok.png)

Hay dos direcciones IPv4 (`10.0.2.15` del NAT y `192.168.10.30` de `labnet`), el ping a DC01 no pierde paquetes y el reloj está sincronizado con la zona horaria `America/Bogota`. Las direcciones IPv6 que aparecen son normales y no se usan en el laboratorio.

## Problemas encontrados

### El reloj no estaba sincronizado
**Síntoma:** `timedatectl` indicaba `System clock synchronized: no`.

![Reloj sin sincronizar](capturas/01-reloj-sin-sincronizar.png)

**Por qué importa:** Wazuh usa certificados entre sus componentes y los agentes, y ordena las alertas por hora. Con el reloj desincronizado pueden aparecer errores de certificados y alertas con la hora equivocada.

**Solución:**
```bash
sudo timedatectl set-ntp true
sudo timedatectl set-timezone America/Bogota
```

**Resultado:** el reloj quedó sincronizado (captura de la verificación, arriba).

*Nota: en esa misma captura, `curl -sI https://packages.wazuh.com` responde `HTTP/2 403`. Es normal: la raíz del sitio no se puede listar. Lo importante es que hay internet y resolución de nombres.*

**Lección:** en un laboratorio con varias máquinas virtuales, la hora debe coincidir en todas antes de instalar un SIEM.
