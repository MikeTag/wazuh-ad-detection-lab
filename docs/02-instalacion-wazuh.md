# 02 · Instalación de Wazuh

## Objetivo
Instalar los componentes centrales de Wazuh (servidor, indexador y panel) en una sola máquina, con el instalador asistido de la guía rápida de la versión 4.14.

## Pasos
```bash
sudo apt update && sudo apt -y upgrade
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
El instalador (versión 4.14.11) añade el repositorio, genera los certificados e instala por orden el indexador, el servidor, Filebeat y el panel.

**Compatibilidad:** la guía rápida de Wazuh lista Ubuntu hasta la versión 24.04 entre los sistemas recomendados. En este laboratorio se usó Ubuntu Server 26.04.1 y la instalación se completó sin problemas.

## Problemas encontrados

### La primera instalación falló en el panel
**Síntoma:** el indexador, el servidor y Filebeat se instalaron, pero la instalación del panel falló y el instalador deshizo todo lo anterior.

![Error al instalar el panel](capturas/02-error-dashboard.png)

**Diagnóstico:** el registro del instalador (`/var/log/wazuh-install.log`) muestra que el paquete del panel (204 MB) se descargó bien, pero no se pudo copiar al disco: el error indica que el disco estaba lleno.

```bash
sudo grep -B 25 "Wazuh dashboard installation failed" /var/log/wazuh-install.log | head -60
```

![Registro del instalador con la causa del error](capturas/02-log-causa.png)

**Causa:** aunque el disco virtual es de 50 GB, el instalador de Ubuntu Server creó el volumen raíz con solo 24 GB y dejó el resto sin asignar.

```bash
df -h /
sudo lvs
lsblk
```

![Volumen de 24 GB sobre una partición de 48 GB](capturas/02-diagnostico-disco.png)

El volumen `ubuntu-lv` medía 24 GB, mientras que la partición `sda3` tenía 48 GB.

**Solución:** ampliar el volumen lógico con todo el espacio libre y redimensionar el sistema de archivos en un solo paso.
```bash
sudo lvextend -r -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
df -h /
```

![Volumen ampliado a 48 GB](capturas/02-ampliar-volumen.png)

**Resultado:** el sistema raíz pasó de 24 GB a 48 GB, con 38 GB libres.

### Segunda instalación, correcta
Se eliminaron los restos vacíos del indexador y se repitió la instalación con el mismo instalador. Esta vez terminó con el mensaje `Installation finished`:

![Resumen de la instalación (contraseña oculta)](capturas/02-instalacion-resumen.png)

**Lección:** con una VM nueva conviene revisar `df -h /` y `lsblk` antes de instalar software grande. El tamaño del disco virtual no es el del volumen donde se instala el sistema.

## Verificación
Los cuatro servicios quedaron activos:

```bash
sudo systemctl is-active wazuh-indexer wazuh-manager filebeat wazuh-dashboard
```

![Los cuatro servicios en estado active](capturas/02-servicios-activos.png)

## Seguridad
- La contraseña del usuario `admin` se imprime al final de la instalación. No se publica en el repositorio, y las capturas la tienen oculta.
- El archivo `wazuh-install-files.tar`, que contiene certificados y contraseñas, está en el `.gitignore`.
