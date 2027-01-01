# Resolución de problemas: red, compatibilidad de hardware y SSH

Información adicional de la **Lección 3, parte 1 · Red, SSH, firewall y Tailscale** del curso **Cómo montar tu propio Servidor de IA Local**. Está orientada a Ubuntu Server 24.04 LTS.

Su objetivo es ayudarte a resolver algunos de los problemas que pueden aparecer dependiendo del hardware y de la configuración de tu equipo.

Consulta únicamente los apartados que necesites:

| Qué te ocurre | Apartado |
|---|---|
| Necesitas una conexión temporal a Internet | [1.1. USB Tethering](#11-usb-tethering-conexión-de-emergencia) |
| Quieres conectarte por Ethernet | [1.2. Configurar Ethernet](#12-configurar-ethernet) |
| Quieres conectarte por Wi-Fi | [1.3. Configurar Wi-Fi](#13-configurar-wi-fi) |
| Ubuntu no reconoce un componente | [2. Compatibilidad de hardware y DKMS](#2-compatibilidad-de-hardware-y-dkms) |
| SSH no está instalado, activo o habilitado | [3. SSH](#3-ssh) |

## 1. Comprobar la red e identificar la IP

### 1.1. USB Tethering: conexión de emergencia

Si Ubuntu no reconoce o no configura tu adaptador Ethernet o Wi-Fi, comparte temporalmente Internet desde tu móvil mediante USB Tethering (anclaje USB) para instalar los controladores o herramientas necesarios.

#### 1.1.1. Compartir la conexión

1. Conecta el móvil al servidor con un cable USB que permita transferir datos.

2. Comprueba que el móvil tiene Internet, por Wi-Fi o datos móviles.

3. Activa la opción de compartir Internet mediante USB en los ajustes del teléfono.

El procedimiento está orientado a Android. Si tu móvil permite compartir su Wi-Fi por USB, puedes desactivar los datos móviles para evitar consumirlos. Si los utilizas, vigila el consumo.

#### 1.1.2. Identificar la interfaz

Ejecuta:

```
ip a
```

Busca la nueva interfaz (`enx0123456789ab`, `usb0` o similar). Si tienes dudas, compara la salida con el anclaje desactivado y activado. Si no aparece, consulta el apartado 1.1.5.

#### 1.1.3. Configurar Netplan

Crea el siguiente archivo para que Ubuntu configure el anclaje USB cada vez que conectes el móvil:

```
sudo nano /etc/netplan/99-usb-tethering.yaml
```

Introduce:

```yaml
network:
  version: 2
  ethernets:
    usb-tethering:
      match:
        name: "enx*"
      dhcp4: true
      optional: true
      dhcp4-overrides:
        route-metric: 1000
```

`enx*` es un comodín que incluye todos los nombres que empiezan por `enx`, ya que el nombre de la interfaz USB puede cambiar al reconectar el móvil. Si empieza por `usb`, utiliza `usb*` en su lugar.

**Atención:** si la interfaz del móvil no empieza por `enx` ni por `usb`, o si otro adaptador coincide con el comodín, utiliza en `name` el nombre completo de la interfaz del móvil, sin `*`. Así evitas configurar otros adaptadores. Tendrás que actualizarlo si cambia de nombre.

- `dhcp4: true`: configura automáticamente la conexión.

- `optional: true`: evita que el arranque espere a esta interfaz.

- `route-metric: 1000`: da preferencia a otras conexiones con una métrica inferior.

Respeta la indentación (espacios, no tabulaciones). Guarda con `Ctrl + O`, confirma con `Enter` y sal con `Ctrl + X`.

Ajusta los permisos y aplica la configuración:

```
sudo chmod 600 /etc/netplan/99-usb-tethering.yaml
sudo netplan apply
```

#### 1.1.4. Comprobar la conexión

Ejecuta:

```
ip a
```

Comprueba que la interfaz USB tiene una dirección IPv4 (línea `inet`). Si no tiene una dirección IPv4, pasa al apartado 1.1.5. Si la tiene, comprueba el acceso a Internet:

```
ping -c 4 1.1.1.1
ping -c 4 google.com
```

Si ambos responden, tienes conexión a Internet. Algunas redes bloquean `ping` aunque tengan Internet.

#### 1.1.5. Si la conexión falla

**No aparece la interfaz USB:** prueba otro cable de datos u otro puerto y reactiva el anclaje. Utiliza `lsusb` para comprobar si Ubuntu detecta el móvil.

**No obtiene una IP:** revisa que el valor de `name` coincida con el nombre de la interfaz (`enx*`, `usb*` o su nombre exacto) y que la indentación del archivo YAML sea correcta. Comprueba si Netplan muestra algún error:

```
sudo netplan --debug apply
```

**Tiene IP, pero no Internet:** comprueba que el móvil tiene Internet y ejecuta `ip route get 1.1.1.1`. El nombre que aparece tras `dev` indica la interfaz que está utilizando el servidor. Si no es la USB y esa conexión no funciona, desconéctala y vuelve a comprobar. Si el primer `ping` responde pero el segundo muestra un error de resolución de nombres, el problema puede estar en el DNS.

#### 1.1.6. Desconectar o eliminar la configuración

Cuando funcione tu conexión Ethernet o Wi-Fi, desactiva el anclaje USB y desconecta el móvil. Netplan conservará la configuración tras reiniciar para que puedas reutilizarla.

Si prefieres eliminar esta configuración:

```
sudo rm /etc/netplan/99-usb-tethering.yaml
sudo netplan apply
```

---

### 1.2. Configurar Ethernet

Ubuntu suele configurar Ethernet automáticamente durante la instalación. Si tu adaptador no quedó configurado durante ese proceso o lo has añadido posteriormente, sigue estos pasos para configurarlo.

#### 1.2.1. Identificar la interfaz Ethernet

Conecta el cable Ethernet y ejecuta:

```
ip a
```

Busca tu interfaz Ethernet, por ejemplo `enp5s0`. Si no aparece, consulta el apartado 2.

#### 1.2.2. Configurar Netplan

Ubuntu utiliza Netplan para configurar la red mediante archivos YAML. Crea el siguiente archivo:

```
sudo nano /etc/netplan/60-ethernet.yaml
```

`nano` abre el archivo para editarlo.

Netplan lee los archivos de configuración por orden de nombre. Los prefijos numéricos permiten organizar ese orden: `60` se lee después de `50` y antes de `99`. Los archivos posteriores pueden completar o sobrescribir ajustes de los anteriores. Esta numeración no determina la prioridad de las conexiones.

Introduce lo siguiente, sustituyendo `enp5s0` por el nombre de tu interfaz:

```yaml
network:
  version: 2
  ethernets:
    enp5s0:
      dhcp4: true
```

`dhcp4: true` obtiene automáticamente la dirección IPv4 y los parámetros de conexión. Respeta la indentación (espacios, no tabulaciones).

Guarda con `Ctrl + O`, confirma con `Enter` y sal con `Ctrl + X`. Ajusta los permisos y aplica la configuración:

```
sudo chmod 600 /etc/netplan/60-ethernet.yaml
sudo netplan apply
```

`chmod 600` permite que solo el propietario del archivo (`root`) pueda leerlo y modificarlo: el `6` representa lectura y escritura, y los dos ceros indican que el grupo y los demás usuarios no tienen permisos.

`netplan apply` aplica la configuración de red.

#### 1.2.3. Comprobar la conexión

Ejecuta:

```
ip a
```

Comprueba que la interfaz Ethernet tiene una dirección IPv4 (línea `inet`). Si no tiene una dirección IPv4, pasa al apartado 1.2.4.

Esa dirección IPv4 es la que utilizarás para acceder al servidor desde tu red.

Si tiene una IP, desactiva cualquier conexión temporal (anclaje USB o Wi-Fi). Para desconectar el Wi-Fi desde la consola del servidor, ejecuta `sudo networkctl down wlp3s0` con el nombre de tu interfaz Wi-Fi. Puedes reactivarlo con `sudo networkctl up wlp3s0`.

Comprueba el acceso a Internet:

```
ping -c 4 1.1.1.1
ping -c 4 google.com
```

Si ambos responden, tienes conexión. El primero prueba el acceso a una IP pública; el segundo, también la resolución de nombres (DNS). Algunas redes bloquean `ping` aunque tengan Internet. Netplan conserva la configuración tras reiniciar.

#### 1.2.4. Si la conexión falla

**No obtiene una IP:** revisa el cable, prueba otro puerto del router y comprueba que el DHCP del router está habilitado (asignación automática de IP). Si creaste el archivo YAML, revisa el nombre de la interfaz y la indentación. Comprueba si Netplan muestra errores:

```
sudo netplan --debug apply
```

**Tiene IP, pero no Internet:** comprueba que el router tiene conexión. Si el primer `ping` responde pero el segundo muestra un error de resolución de nombres, el problema puede estar en el DNS.

Para eliminar la configuración, solo si creaste el archivo en este apartado:

```
sudo rm /etc/netplan/60-ethernet.yaml
sudo netplan apply
```

---

### 1.3. Configurar Wi-Fi

Ubuntu Server está pensado principalmente para conexiones por cable, por lo que su instalación base no incluye las herramientas necesarias para gestionar redes inalámbricas. Aunque el instalador puede incorporar algunas de ellas al detectar un adaptador Wi-Fi, vamos a asegurarnos de que disponemos de todas las que necesitaremos.

#### 1.3.1. Instalar las herramientas necesarias

Si aún no tienes Internet, utiliza una conexión temporal mediante Ethernet o el anclaje USB del apartado 1.1. Ejecuta:

```
sudo apt update
sudo apt install iw wpasupplicant
```

`iw` permite consultar las interfaces y redes inalámbricas. El paquete `wpasupplicant` proporciona `wpa_supplicant`, que gestiona la conexión y autenticación Wi-Fi.

#### 1.3.2. Identificar la interfaz Wi-Fi

Ejecuta:

```
iw dev
```

Busca el nombre que aparece después de `Interface`, por ejemplo `wlp3s0`. Utiliza el nombre de tu interfaz en los siguientes pasos.

Si no aparece ninguna, consulta el apartado 2, Compatibilidad de hardware y DKMS.

#### 1.3.3. Buscar redes disponibles

Si no conoces el nombre exacto de tu red Wi-Fi, ejecuta estos comandos sustituyendo `wlp3s0` por el nombre de tu interfaz:

```
sudo ip link set wlp3s0 up
sudo iw dev wlp3s0 scan | grep 'SSID:'
```

El primer comando activa la interfaz para poder escanear. El segundo muestra los nombres de las redes disponibles (`SSID`).

#### 1.3.4. Configurar Netplan

Ubuntu utiliza Netplan para configurar la red mediante archivos de texto en formato YAML. Para configurar el Wi-Fi por primera vez, ejecuta los siguientes comandos:

```
sudo touch /etc/netplan/60-wifi.yaml
sudo chmod 600 /etc/netplan/60-wifi.yaml
sudo nano /etc/netplan/60-wifi.yaml
```

- `touch` crea el archivo.

- `chmod 600` permite que solo el propietario del archivo (`root`) pueda leerlo y modificarlo: el `6` representa lectura y escritura, y los dos ceros indican que el grupo y los demás usuarios no tienen permisos. Así protegemos la contraseña del Wi-Fi.

- `nano` abre el archivo para editarlo.

Netplan lee los archivos de configuración por orden de nombre. Los prefijos numéricos permiten organizar ese orden: `60` se lee después de `50` y antes de `99`. Los archivos posteriores pueden completar o sobrescribir ajustes de los anteriores. Esta numeración no determina la prioridad de las conexiones.

Para una red doméstica WPA, WPA2 o WPA3-Personal, utiliza esta configuración:

```yaml
network:
  version: 2
  wifis:
    wlp3s0:
      dhcp4: true
      access-points:
        "NOMBRE_DE_TU_WIFI":
          password: "CONTRASEÑA_DE_TU_WIFI"
```

Sustituye `wlp3s0`, el nombre de la red y la contraseña por tus datos. Mantén las comillas y respeta la indentación (espacios, no tabulaciones). `dhcp4: true` permite obtener automáticamente la dirección IPv4 y los parámetros de conexión.

Si la contraseña contiene comillas dobles (`"`), antepón una barra invertida (`\`) a cada una. Si contiene una barra invertida, escríbela dos veces. Por ejemplo, la contraseña `Mi"clave\5` se escribe `"Mi\"clave\\5"`.

Guarda con `Ctrl + O`, confirma con `Enter` y sal con `Ctrl + X`. No compartas el contenido del archivo: contiene tu contraseña.

Aplica la configuración:

```
sudo netplan apply
```

`netplan apply` aplica la configuración de red.

#### 1.3.5. Comprobar la conexión

Ejecuta estos comandos sustituyendo `wlp3s0` por el nombre de tu interfaz:

```
iw dev wlp3s0 link
ip a
```

En la salida de `iw`, comprueba que aparece `Connected to` y el nombre de tu red (`SSID`). En la salida de `ip a`, comprueba que la interfaz Wi-Fi tiene una dirección IPv4 (línea `inet`). Si no conecta a la red o no obtiene una dirección IPv4, pasa al apartado 1.3.6.

Esa dirección IPv4 es la que utilizarás para acceder al servidor desde tu red.

Si todo está en orden, desconecta el anclaje USB o el cable Ethernet si los utilizaste temporalmente y comprueba el acceso a Internet:

```
ping -c 4 1.1.1.1
ping -c 4 google.com
```

Si ambos responden, tienes conexión. El primero prueba el acceso a una IP pública; el segundo, también la resolución de nombres (DNS). Algunas redes bloquean `ping` aunque tengan Internet. Netplan conserva la configuración tras reiniciar.

#### 1.3.6. Si la conexión falla

**No conecta a la red:** comprueba el nombre de la interfaz, el nombre de la red y la contraseña. Revisa la indentación del archivo y los errores de Netplan:

```
sudo netplan --debug apply
```

Si sigue sin conectarse a la red Wi-Fi, consulta sus registros, sustituyendo `wlp3s0` por tu interfaz:

```
sudo journalctl -b -u netplan-wpa-wlp3s0.service --no-pager
```

`journalctl` permite consultar los registros del sistema. En este caso, los del servicio que gestiona la conexión Wi-Fi durante el arranque actual.

**Conecta, pero no obtiene una IP:** comprueba que el router asigna direcciones IP automáticamente (DHCP). Consulta el estado de la interfaz con `networkctl status wlp3s0`, sustituyendo `wlp3s0` por el nombre de tu interfaz.

**Tiene IP, pero no Internet:** comprueba que el router tiene conexión. Si el primer `ping` responde pero el segundo muestra un error de resolución de nombres, el problema puede estar en el DNS.

Si quieres eliminar la configuración creada en este apartado:

```
sudo rm /etc/netplan/60-wifi.yaml
sudo netplan apply
```

---

## 2. Compatibilidad de hardware y DKMS

Linux incorpora soporte para una gran cantidad de dispositivos a través de su kernel, el núcleo del sistema operativo.

Sin embargo, dependiendo del hardware y de la versión del kernel, algunos componentes pueden necesitar controladores adicionales para funcionar correctamente.

### 2.1. Identificar el dispositivo y el kernel

Para consultar la versión del kernel, ejecuta:

```
uname -r
```

Para identificar dispositivos PCI y PCIe, como tarjetas gráficas y adaptadores de red, ejecuta:

```
lspci -nnk
```

La línea `Kernel driver in use`, si aparece, indica qué controlador está utilizando el dispositivo.

Para identificar dispositivos conectados mediante USB, ejecuta:

```
lsusb
```

En la salida de `lspci` o `lsusb`, busca el modelo de tu dispositivo y su identificador de fabricante y dispositivo, que tendrá un formato similar a `1234:5678`.

### 2.2. Buscar una solución

Con esta información, busca soluciones específicas para tu dispositivo, teniendo en cuenta la versión de Ubuntu y del kernel que estás utilizando.

Dependiendo del hardware, puede ser necesario:

- Instalar firmware adicional.

- Instalar un controlador específico.

- Utilizar una versión del kernel compatible.

Prioriza los repositorios oficiales de Ubuntu, la documentación del fabricante y los proyectos originales que desarrollan los controladores. Si necesitas una conexión temporal a Internet para instalar un controlador, consulta el apartado 1.1.

Si se trata de un adaptador de red, cuando Ubuntu lo reconozca configura la conexión con el apartado 1.2 (Ethernet) o 1.3 (Wi-Fi).

### 2.3. Qué es DKMS

Durante tu búsqueda es posible que encuentres controladores cuya instalación se realiza mediante DKMS (*Dynamic Kernel Module Support*).

DKMS es una herramienta que permite compilar, instalar y mantener módulos externos del kernel. Un módulo es un componente que amplía las funciones del kernel, por ejemplo, para controlar un dispositivo.

Su principal ventaja es que puede recompilar automáticamente estos módulos cuando se actualiza el kernel, siempre que sean compatibles con la nueva versión.

DKMS no es un controlador universal. Necesitas disponer de un controlador compatible con tu dispositivo y seguir sus instrucciones de instalación.

Con Secure Boot activado, el kernel puede rechazar módulos que no tengan una firma de confianza. Evitar estas dificultades al instalar controladores externos es uno de los motivos por los que desactivamos Secure Boot durante la preparación del servidor.

---

## 3. SSH

### 3.1. Instalar y activar OpenSSH Server

Si no seleccionaste `Install OpenSSH Server` durante la instalación de Ubuntu, puedes instalarlo ahora:

```
sudo apt install openssh-server
```

En Ubuntu Server 24.04, SSH se inicia por defecto bajo demanda mediante `ssh.socket`. Para comprobar que está habilitado y activo, ejecuta:

```
sudo systemctl status ssh.socket --no-pager
```

Si en `Loaded` aparece `enabled` y en `Active` aparece `active`, el socket está correctamente habilitado y en funcionamiento. Es posible que `sudo systemctl status ssh` muestre `inactive (dead)` si aún no has recibido ninguna conexión. Puedes continuar con la lección.

Si el socket está inactivo o deshabilitado, ejecuta:

```
sudo systemctl enable --now ssh.socket
```

`enable` lo habilita para los próximos arranques y `--now` lo inicia en ese momento.

Vuelve a comprobar el estado del socket antes de continuar con la lección.

---

## Documentación oficial

### Red y conectividad

- [Android — Compartir Internet mediante USB](https://support.google.com/android/answer/9059108?hl=es)

- [Ubuntu Server — Configuración de red](https://ubuntu.com/os/docs/latest/explanation/networking/configuring-networks/)

- [Netplan — Ejemplos de configuración](https://netplan.readthedocs.io/en/latest/examples/)

- [Ubuntu 24.04 — Referencia de configuración de Netplan](https://manpages.ubuntu.com/manpages/noble/man5/netplan.5.html)

- [Netplan — Seguridad y permisos de archivos](https://netplan.readthedocs.io/en/stable/security/)

- [Ubuntu 24.04 — Manual de networkctl](https://manpages.ubuntu.com/manpages/noble/man1/networkctl.1.html)

- [systemd — Consulta de registros (journalctl)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

### Compatibilidad de hardware y DKMS

- [Ubuntu 24.04 — Manual de lspci](https://manpages.ubuntu.com/manpages/noble/man8/lspci.8.html)

- [Ubuntu 24.04 — Manual de lsusb](https://manpages.ubuntu.com/manpages/noble/man8/lsusb.8.html)

- [Ubuntu 24.04 — Manual de DKMS](https://manpages.ubuntu.com/manpages/noble/man8/dkms.8.html)

- [Ubuntu — UEFI Secure Boot](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/)

### SSH

- [Ubuntu Server — OpenSSH Server](https://ubuntu.com/os/docs/latest/how-to/security/ssh/openssh-server/)

- [Ubuntu 24.04 LTS — Notas de la versión (OpenSSH)](https://documentation.ubuntu.com/release-notes/24.04/#openssh)

- [systemd — Administración de servicios (systemctl)](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
