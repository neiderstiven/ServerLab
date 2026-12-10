# Guía de comandos: Debian, Coolify y SSH

Esta guía reúne los comandos utilizados para preparar Debian en
VirtualBox, instalar Coolify, configurar la red y conectarse desde
Windows mediante SSH.

## 1. Convenciones

-   **Debian:** comandos que se ejecutan dentro de la máquina virtual
    Debian, ya sea en su terminal o mediante SSH.
-   **Windows / PowerShell:** comandos que se ejecutan en PowerShell de
    Windows, no dentro de Debian.
-   Cuando un comando empieza por `sudo`, se ejecuta con permisos de
    administrador y puede pedir la contraseña del usuario de Debian.

------------------------------------------------------------------------

## 2. Actualizar Debian e instalar herramientas básicas

### Actualizar la lista de paquetes

**Debian**

``` bash
sudo apt update
```

Descarga la información más reciente de los paquetes disponibles en los
repositorios configurados.

### Instalar actualizaciones

**Debian**

``` bash
sudo apt upgrade -y
```

Instala las actualizaciones disponibles. `-y` acepta automáticamente las
confirmaciones habituales.

### Instalar herramientas útiles

**Debian**

``` bash
sudo apt install -y curl wget git nano htop ca-certificates gnupg
```

Instala herramientas comunes: - `curl` y `wget`: descargar recursos
desde Internet. - `git`: trabajar con repositorios Git. - `nano`: editar
archivos desde la terminal. - `htop`: observar procesos y consumo de
recursos. - `ca-certificates` y `gnupg`: certificados y herramientas
criptográficas.

------------------------------------------------------------------------

## 3. Crear y activar 2 GB de Swap

El Swap es espacio en disco que Linux puede utilizar como memoria
virtual cuando la RAM se llena. Es más lento que la RAM; no la
reemplaza.

**Debian**

``` bash
sudo fallocate -l 2G /swapfile
```

Crea un archivo de 2 GB llamado `/swapfile`.

``` bash
sudo chmod 600 /swapfile
```

Restringe sus permisos para que solo `root` pueda leerlo y escribirlo.

``` bash
sudo mkswap /swapfile
```

Prepara el archivo para utilizarlo como Swap.

``` bash
sudo swapon /swapfile
```

Activa el Swap inmediatamente. Si responde
`Dispositivo o recurso ocupado`, puede significar que ya está activado.

``` bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Añade una entrada a `/etc/fstab` para que el Swap se active
automáticamente al iniciar Debian.

``` bash
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
```

Configura una preferencia moderada para que Linux no recurra al Swap
demasiado pronto.

``` bash
sudo sysctl --system
```

Carga los parámetros de configuración del sistema.

### Comprobar el Swap

``` bash
sudo swapon --show
```

Muestra los dispositivos o archivos Swap activos. Debe aparecer
`/swapfile` con un tamaño aproximado de `2G`.

``` bash
free -h
```

Muestra el uso de memoria RAM y Swap en unidades legibles. Busca la fila
`Swap`.

------------------------------------------------------------------------

## 4. Comprobar Internet, SSH y recursos

### Probar conexión a Internet

**Debian**

``` bash
ping -c 4 deb.debian.org
```

Envía cuatro solicitudes para comprobar la conectividad con un servidor
de Debian.

``` bash
ping -c 4 1.1.1.1
```

Prueba conectividad usando una dirección IP, sin depender de DNS.

``` bash
ping -c 4 google.com
```

Prueba conectividad y resolución de nombres DNS.

### Comprobar el servicio SSH

``` bash
sudo systemctl status ssh
```

Muestra el estado del servidor SSH. El estado esperado es
`active (running)`.

``` bash
sudo systemctl enable ssh
```

Configura SSH para que arranque automáticamente con Debian.

``` bash
sudo systemctl start ssh
```

Inicia el servicio SSH ahora.

### Consultar recursos del sistema

``` bash
nproc
```

Muestra el número de procesadores lógicos disponibles.

``` bash
free -h
```

Muestra RAM y Swap.

``` bash
df -h /
```

Muestra el espacio utilizado y disponible en el sistema de archivos
raíz.

------------------------------------------------------------------------

## 5. Instalar y comprobar Coolify

### Instalar Coolify

**Debian**

``` bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

Descarga el instalador oficial de Coolify y lo ejecuta con permisos de
administrador. Requiere conexión a Internet.

### Comprobar contenedores

``` bash
sudo docker ps
```

Muestra los contenedores Docker que están ejecutándose. Sirve para
comprobar si los servicios de Coolify están activos.

### Consultar la IP de Debian

``` bash
hostname -I
```

Muestra las direcciones IP asignadas a Debian. En VirtualBox con
adaptador puente, normalmente se verá una IP de la red local.

La dirección habitual para abrir el panel de Coolify durante esta prueba
es:

``` text
http://IP_DE_DEBIAN:8000
```

Sustituye `IP_DE_DEBIAN` por la dirección real de la máquina.

------------------------------------------------------------------------

## 6. Diagnosticar y configurar la red

### Consultar rutas, puerta de enlace e IP

**Debian**

``` bash
ip route
```

Muestra las rutas de red. En la salida que revisamos: - Interfaz:
`enp0s3` - Puerta de enlace: `192.168.78.1` - IP asignada inicialmente:
`192.168.78.224`

``` bash
ip -4 addr
```

Muestra las direcciones IPv4 de las interfaces de red.

### Comprobar qué gestor de red está activo

``` bash
systemctl is-active NetworkManager
```

Comprueba si NetworkManager está activo.

``` bash
systemctl is-active networking
```

Comprueba si el servicio tradicional `networking` está activo.

En esta máquina, el resultado fue `inactive` para NetworkManager y
`active` para networking.

### Ver el archivo de interfaces

``` bash
cat /etc/network/interfaces
```

Muestra la configuración de interfaces de red de Debian.

Para editarlo:

``` bash
sudo nano /etc/network/interfaces
```

### Configuración estática utilizada en la práctica

El archivo quedó con esta configuración para la interfaz `enp0s3`:

``` text
# This file describes the network interfaces available on your system
# and how to activate them.

source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 192.168.78.250
    netmask 255.255.255.0
    gateway 192.168.78.1
    dns-nameservers 1.1.1.1 8.8.8.8

iface enp0s3 inet6 auto
```

**Importante:** esta configuración corresponde a la red de la máquina
virtual en ese momento. No copies esos valores a otra red sin comprobar
primero su rango, puerta de enlace y disponibilidad de la IP. Lo más
seguro es reservar la dirección en el router o confirmar que está fuera
del rango DHCP.

### Comprobar si una IP parece estar libre

Primero se instaló la herramienta:

``` bash
sudo apt install -y iputils-arping
```

Después se comprobó la dirección `192.168.78.250`:

``` bash
sudo arping -D -I enp0s3 -c 4 192.168.78.250
```

Envía solicitudes ARP para detectar si otro dispositivo de la red está
usando esa IP. `Received 0 response(s)` indica que no hubo respuestas,
pero no garantiza por sí solo que la dirección nunca vaya a entrar en
conflicto.

### Aplicar la configuración

``` bash
sudo systemctl restart networking
```

Reinicia el servicio de red. Puede interrumpir la conexión SSH; por eso
es preferible hacerlo desde la consola de VirtualBox o tener acceso
alternativo a la máquina.

Para reiniciar Debian:

``` bash
sudo reboot
```

Para apagar Debian:

``` bash
sudo poweroff
```

Después de aplicar la configuración, se verificó la IP con:

``` bash
ip -4 addr show enp0s3
```

------------------------------------------------------------------------

## 7. Conectarse desde Windows mediante SSH

Una vez que el servidor SSH está activo y conoces la IP de Debian, abre
**PowerShell en Windows**.

### Conectarse a Debian

**Windows / PowerShell**

``` powershell
ssh admin-user@192.168.78.250
```

Abre una sesión SSH con el usuario `admin-user` en la IP indicada. Si el
nombre de usuario o la IP son distintos, reemplázalos.

La primera vez puede preguntar si confías en el servidor. Escribe `yes`
para guardar su huella digital.

### Salir de la sesión SSH

Dentro de Debian, ejecuta:

``` bash
exit
```

Cierra la sesión remota y regresa a PowerShell. También puedes usar
`Ctrl + D`.

------------------------------------------------------------------------

## 8. Crear claves SSH en Windows

La clave se genera en el equipo desde el que se inicia la conexión. En
nuestro caso, Windows es el cliente y Debian es el servidor; por eso el
par de claves se creó en Windows.

**Windows / PowerShell**

``` powershell
ssh-keygen -t ed25519 -C "windows-debian-coolify"
```

Cuando pregunte dónde guardar la clave, presiona Enter para aceptar la
ruta predeterminada. Si ya existe una clave con ese nombre, no la
sobrescribas sin asegurarte de que no la necesitas.

Cuando solicite una `passphrase`, puedes crear una contraseña para
proteger la clave privada o dejarla vacía presionando Enter dos veces.

### Archivos creados

En la ubicación predeterminada:

``` text
C:\Users\TU_USUARIO\.ssh\
```

Se crean: - `id_ed25519`: clave privada. No compartir, no enviar y no
subir a GitHub. - `id_ed25519.pub`: clave pública. Esta sí se instala en
Debian.

Para abrir la carpeta desde PowerShell:

``` powershell
explorer $env:USERPROFILE\.ssh
```

Para listar su contenido:

``` powershell
dir $env:USERPROFILE\.ssh -Force
```

Para mostrar la clave pública:

``` powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

------------------------------------------------------------------------

## 9. Instalar la clave pública en Debian

Este comando se ejecuta en **PowerShell de Windows**, no dentro de la
terminal de Debian:

``` powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh admin-user@192.168.78.250 "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys"
```

Qué hace: 1. Lee el contenido de la clave pública de Windows. 2. Se
conecta a Debian mediante SSH. 3. Crea `~/.ssh` si todavía no existe. 4.
Añade la clave pública a `~/.ssh/authorized_keys`. 5. Establece permisos
restrictivos para el archivo.

Durante la primera instalación puede solicitar la contraseña actual del
usuario `admin-user` de Debian.

### Probar la autenticación con clave

Cierra la sesión actual con `exit` y, desde PowerShell, ejecuta:

``` powershell
ssh admin-user@192.168.78.250
```

Si todo está correcto, ya no debería pedir la contraseña de la cuenta
Debian. Si configuraste una `passphrase`, puede pedir esa frase para
desbloquear la clave privada.

**No desactives la autenticación por contraseña del servidor hasta
comprobar que puedes entrar con la clave y que tienes otra forma de
administrar la máquina.**

------------------------------------------------------------------------

## 10. Resumen de comandos de uso frecuente

  Objetivo                       Comando
  ------------------------------ ---------------------------------
  Ver IP                         `hostname -I`
  Ver rutas y puerta de enlace   `ip route`
  Ver memoria y Swap             `free -h`
  Ver Swap activo                `sudo swapon --show`
  Ver contenedores activos       `sudo docker ps`
  Ver estado de SSH              `sudo systemctl status ssh`
  Iniciar SSH                    `sudo systemctl start ssh`
  Habilitar SSH al arrancar      `sudo systemctl enable ssh`
  Reiniciar Debian               `sudo reboot`
  Apagar Debian                  `sudo poweroff`
  Salir de SSH                   `exit`
  Conectarse desde Windows       `ssh admin-user@192.168.78.250`

## 11. Notas de seguridad y mantenimiento

-   No compartas `id_ed25519`; es la clave privada.
-   Puedes compartir la clave pública `id_ed25519.pub` para instalarla
    en servidores autorizados.
-   Mantén actualizado Debian con `sudo apt update` y
    `sudo apt upgrade`.
-   Una IP estática debe pertenecer al rango correcto y no estar
    asignada a otro equipo. Una reserva DHCP en el router suele ser una
    opción más sencilla y segura.
-   Si cambias la IP de Debian, actualiza también el comando SSH y la
    dirección del panel Coolify.
-   No expongas el panel administrativo de Coolify directamente a
    Internet sin configurar adecuadamente el acceso y la seguridad.
