# Resolución de problemas: daemon de persistencia y configuración de la GPU NVIDIA

Información adicional de la **Lección 3, parte 2 · GPU NVIDIA** del curso **Cómo montar tu propio Servidor de IA Local**. Está orientada a Ubuntu Server 24.04 LTS.

Su objetivo es ayudarte a resolver los problemas que puedan aparecer al configurar la GPU NVIDIA y a modificar, reaplicar o revertir los ajustes realizados durante la lección.

Consulta únicamente los apartados que necesites:

| Qué necesitas | Apartado |
|---|---|
| El daemon de persistencia no está activo o no existe | [1. Resolver problemas con el daemon de persistencia](#1-resolver-problemas-con-el-daemon-de-persistencia) |
| Modificar, reaplicar, recuperar o revertir los ajustes | [2. Modificar o revertir la configuración](#2-modificar-o-revertir-la-configuración) |

## 1. Resolver problemas con el daemon de persistencia

Si `systemctl is-active nvidia-persistenced` no devuelve `active`, consulta el estado del servicio:

```
systemctl status nvidia-persistenced --no-pager
```

**Si el servicio no existe** (`Unit nvidia-persistenced.service could not be found`), instala el paquete `nvidia-compute-utils` correspondiente a tu controlador.

Por ejemplo, si tu controlador es la versión 595 en su variante `-server-open`, instala:

```
sudo apt install nvidia-compute-utils-595-server
```

Adapta el nombre del paquete siguiendo el mismo criterio que utilizaste para instalar `nvidia-utils` durante la lección.

Una vez instalado el paquete, o **si el servicio ya existe pero no está activo**, reinicia el servidor. Ubuntu inicia el daemon durante el arranque, al cargar el controlador:

```
sudo reboot
```

Tras reconectarte, comprueba de nuevo su estado:

```
systemctl is-active nvidia-persistenced
```

Si `is-active` devuelve `active`, continúa con la lección. Si sigue sin arrancar, ejecuta `nvidia-smi`: si también muestra un error, el problema está en el controlador y no en el daemon. Si `nvidia-smi` funciona, consulta los registros del servicio para identificar el origen del problema y buscar una solución específica.

Ejecuta:

```
sudo journalctl -b -u nvidia-persistenced.service --no-pager
```

`journalctl` permite consultar los registros del sistema:

- `-b`: selecciona el arranque actual.

- `-u`: selecciona el servicio que quieres consultar.

- `--no-pager`: muestra los registros directamente en la terminal.

---

## 2. Modificar o revertir la configuración

### 2.1. Modificar la configuración

Abre el archivo del servicio:

```
sudo nano /etc/systemd/system/nvidia-power-limit.service
```

Realiza los cambios que necesites siguiendo las indicaciones del vídeo. Guarda con `Ctrl + O`, confirma con `Enter` y sal con `Ctrl + X`.

Para aplicar los cambios, reinicia el servidor:

```
sudo reboot
```

Tras reconectarte, comprueba los ajustes con `nvidia-smi`. Si no se han aplicado, consulta el estado del servicio:

```
systemctl status nvidia-power-limit.service --no-pager
```

Si aparece `failed`, revisa que el UUID sea correcto y que el límite de potencia esté dentro del rango que admite tu gráfica.

### 2.2. Revertir la configuración

Para restaurar los valores predeterminados del modo persistente y del límite de potencia, deshabilita nuestro servicio y reinicia el servidor cuando no tengas trabajos activos:

```
sudo systemctl disable --now nvidia-power-limit.service
sudo reboot
```

Tras reconectarte, comprueba los ajustes con `nvidia-smi`.

El archivo de configuración se conserva. Si más adelante quieres recuperar los ajustes personalizados, vuelve a habilitar el servicio:

```
sudo systemctl enable --now nvidia-power-limit.service
```

Comprueba de nuevo los ajustes con `nvidia-smi`.

---

## Documentación oficial

- [Ubuntu Server — Instalación de controladores NVIDIA](https://ubuntu.com/os/docs/latest/how-to/graphical-interface/gpu-drivers/install-nvidia-drivers/)

- [NVIDIA — Persistence Daemon](https://docs.nvidia.com/deploy/driver-persistence/latest/persistence-daemon.html)

- [NVIDIA — Persistencia de los ajustes de la GPU](https://docs.nvidia.com/deploy/driver-persistence/latest/data-persistence.html)

- [NVIDIA — Documentación de nvidia-smi](https://docs.nvidia.com/deploy/nvidia-smi/index.html)

- [systemd — Administración de servicios (systemctl)](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)

- [systemd — Consulta de registros (journalctl)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
