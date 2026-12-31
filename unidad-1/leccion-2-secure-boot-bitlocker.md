# ⚠️ Secure Boot y BitLocker: comprobaciones previas

Información adicional de la **Lección 2 · Instalar Ubuntu Server** del curso **Cómo montar tu propio Servidor de IA Local**.

Si en tu ordenador no hay ningún Windows que quieras conservar, puedes saltarte esta guía.

En este tutorial desactivamos Secure Boot para simplificar la administración de controladores NVIDIA, módulos del kernel y otras modificaciones avanzadas de Ubuntu Server.

**Si utilizas Windows con BitLocker o cifrado del dispositivo, realiza estas comprobaciones ANTES de desactivar Secure Boot.** El cambio podría provocar que Windows solicite una clave de recuperación.

## 1. Comprueba el cifrado

Abre PowerShell como administrador y ejecuta:

`manage-bde -status`

Comprueba el estado de protección y cifrado de la unidad donde está instalado Windows.

Si está cifrada, continúa con las siguientes precauciones.

## 2. Localiza tu clave de recuperación

Si utilizas una cuenta personal de Microsoft, puedes consultar las claves de recuperación asociadas a tu cuenta:

[https://account.microsoft.com/devices/recoverykey](https://account.microsoft.com/devices/recoverykey)

Comprueba que la clave corresponde a tu dispositivo.

**Guárdala fuera del ordenador**, por ejemplo en papel o en el móvil. Si Windows la pide al arrancar, no podrás consultarla en ese mismo equipo.

También puede estar guardada en otro lugar o administrada por una organización.

Si no dispones de la clave, **no modifiques Secure Boot** hasta resolverlo.

## 3. Suspende temporalmente BitLocker

Si has confirmado que dispones de la clave, puedes suspender temporalmente la protección antes de modificar el firmware.

Desde PowerShell como administrador:

`Suspend-BitLocker -MountPoint "C:" -RebootCount 0`

Sustituye `C:` por la letra correspondiente si Windows está instalado en otra unidad.

Este comando requiere que el módulo de PowerShell para BitLocker esté disponible. Si no lo está, utiliza esta alternativa:

`manage-bde -protectors -disable C: -rc 0`

En ambos comandos, el `0` mantiene la protección suspendida hasta que la reactives tú en el paso 5.

La suspensión no descifra el disco, pero reduce temporalmente su protección. No dejes el equipo en ese estado más tiempo del necesario.

## 4. Desactiva Secure Boot y comprueba Windows

Modifica Secure Boot desde la BIOS. Aprovecha para hacer ahora el resto de los ajustes de BIOS de la lección, porque otros cambios de firmware también pueden provocar que se solicite la clave.

Después, inicia Windows y comprueba que funciona correctamente.

Si solicita la clave de recuperación, utiliza la que has guardado previamente.

Si Windows no arranca, vuelve a la BIOS y deja los ajustes como estaban antes de cambiarlos.

Si sigues sin poder arrancar Windows o no puedes verificar el estado de su cifrado, no continúes con la instalación de Ubuntu hasta resolverlo.

## 5. Reactiva BitLocker

Cuando Windows funcione correctamente, vuelve a abrir PowerShell como administrador y ejecuta:

`Resume-BitLocker -MountPoint "C:"`

Si utilizaste la alternativa del paso 3:

`manage-bde -protectors -enable C:`

Comprueba el resultado con:

`manage-bde -status`

La unidad deberá mostrar nuevamente la protección activada.

Si BitLocker estaba configurado para utilizar Secure Boot como parte de sus comprobaciones, revisa que pueda funcionar correctamente con la nueva configuración antes de dar el procedimiento por terminado.

No es necesario desactivar permanentemente el cifrado de Windows para instalar Ubuntu.

## Otras precauciones

Después de instalar Ubuntu, inicia Windows desde el menú de arranque UEFI, como se explica en el vídeo. Si lo inicias desde el gestor de arranque de Ubuntu, BitLocker podría solicitar la clave de recuperación.

Algunos juegos de Windows con sistema antitrampas exigen que Secure Boot esté activado. Tenlo en cuenta si juegas en el mismo ordenador.

Si tu ordenador pertenece a una empresa o centro educativo, consulta con su administrador antes de modificar Secure Boot o BitLocker.

## Documentación oficial

Microsoft — BitLocker:

[https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/)

Ubuntu — Secure Boot:

[https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/)

Ubuntu — Instalación de Ubuntu Server:

[https://ubuntu.com/os/docs/latest/tutorial/install-ubuntu/install-ubuntu-server/](https://ubuntu.com/os/docs/latest/tutorial/install-ubuntu/install-ubuntu-server/)
