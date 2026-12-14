# 06 · Regla personalizada de Wazuh

## Objetivo
Pasar de **leer** alertas a **crear** una detección. En el [INC-03](../incidentes/INC-03-usuario-agregado-a-grupo-privilegiado.md) se vio que un cambio en `Admins. del dominio` genera una alerta de nivel 12 y que lo hizo la cuenta integrada `Administrador`. La regla sube la severidad de ese caso concreto: un cambio en ese grupo hecho con la cuenta integrada, algo que en producción conviene vigilar de cerca.

## La regla
Las reglas propias se escriben en `/var/ossec/etc/rules/local_rules.xml` del servidor Wazuh (WAZUH01):

```xml
<group name="windows,windows_security,custom,">
  <rule id="100100" level="14">
    <if_sid>60159</if_sid>
    <field name="win.eventdata.subjectUserName">^Administrador$</field>
    <description>Cambio en el grupo $(win.eventdata.targetUserName) hecho con la cuenta integrada $(win.eventdata.subjectUserName)</description>
    <mitre>
      <id>T1098</id>
    </mitre>
  </rule>
</group>
```

| Elemento | Qué hace |
|---|---|
| `id="100100"` | Identificador propio. Wazuh reserva los números a partir de 100000 para reglas personalizadas |
| `level="14"` | Severidad: sube de 12 a 14 (banda alta del panel) |
| `<if_sid>60159</if_sid>` | La regla es **hija** de `60159` (*Domain Admins Group Changed*): solo se evalúa cuando esa regla ya coincidió |
| `<field name="win.eventdata.subjectUserName">` | Condición adicional: solo si la cuenta que hizo el cambio es `Administrador` |
| `<description>` | Texto de la alerta, con datos del propio evento (`$(campo)`) |
| `<mitre>` | Etiqueta de ATT&CK: T1098 (Account Manipulation) |

## Aplicar la regla
Se comprobó la sintaxis y se reinició el servicio:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
sudo systemctl is-active wazuh-manager
```

![Comprobación de la sintaxis, reinicio y servicio activo](capturas/06-regla-analysisd.png)

La comprobación solo muestra un mensaje informativo (sin errores) y el servicio queda `active`.

## Prueba
Se repitió el cambio de grupo con una cuenta que ya existía (`cdiaz`) y se revirtió enseguida:

```powershell
Add-ADGroupMember -Identity "Admins. del dominio" -Members cdiaz
Start-Sleep -Seconds 20
Remove-ADGroupMember -Identity "Admins. del dominio" -Members cdiaz -Confirm:$false
Get-ADGroupMember "Admins. del dominio" | Select-Object Name, SamAccountName
```

![Prueba en DC01: el grupo vuelve a tener solo a Administrador](capturas/06-regla-prueba-powershell.png)

En Wazuh, con la consulta que busca tanto la regla original como la nueva:

```
agent.name:DC01 AND rule.id:(60159 OR 100100)
```

![Dos alertas de la regla 100100, nivel 14, con la etiqueta T1098](capturas/06-regla-wazuh-100100.png)

## Resultado
| | Antes (INC-03) | Ahora |
|---|---|---|
| Regla | `60159` | `100100` |
| Nivel | 12 | **14** |
| Descripción | Domain Admins Group Changed | Cambio en el grupo *Admins. del dominio* hecho con la cuenta integrada *Administrador* |
| Etiqueta de ATT&CK | T1484 (la de Wazuh) | **T1098** (la que mejor describe el cambio) |

Hay dos alertas, una por la alta (`4728`) y otra por la baja (`4729`). Aparece solo la regla `100100`: **la regla hija sustituye a la original** para ese evento, y no se generan las dos.

## Limitaciones
- **El nombre de la cuenta depende del idioma.** La regla busca `Administrador`; en un dominio en inglés habría que usar `Administrator`. Una versión más portable usaría una expresión que acepte ambos.
- **Dispara también al quitar un miembro** (`4729`), no solo al agregar. Se puede acotar al evento `4728` si solo interesan las altas.
- **Solo vigila a la cuenta integrada.** Un cambio en el grupo con otra cuenta de administrador sigue generando la alerta original, de nivel 12.
- Se probó con un solo caso.

## Mejoras posibles
- Una regla de **correlación**: cuenta creada y agregada a un grupo privilegiado en poco tiempo (el patrón de los INC-02 y INC-03 juntos), usando `if_matched_sid` con una ventana de tiempo.
- Aceptar el nombre de la cuenta en español y en inglés.
- Enviar una notificación por correo cuando salte esta regla.

## Aprendizajes
- Una regla propia es una **regla hija**: aprovecha el trabajo de la original y solo añade una condición.
- Cambiar una severidad es una decisión de negocio: aquí se justifica porque ese grupo tiene control total del dominio.
- Hay que comprobar la sintaxis antes de reiniciar el servicio, para no dejar el analizador roto.
