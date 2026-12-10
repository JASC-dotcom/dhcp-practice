# DHCP Práctica A — Servidor DHCP, router y NAT en Linux / Autor: José Antonio Santiago Cabrera

Repositorio de la práctica de configuración automática de red con el servidor ISC DHCP (`isc-dhcp-server`) sobre Debian 12, desplegado con Vagrant y VirtualBox. Incluye un servidor (`server`) conectado a una red pública y a una red interna (`intnet`, `192.168.57.0/24`), un cliente con concesión dinámica (`c1`), un cliente con IP fija reservada por MAC (`printer`), el enrutamiento con NAT para que la red interna salga a la red pública y la automatización completa con `server.sh` y `client.sh`: tras un `vagrant up` todo queda instalado, configurado y funcionando.

## Documentación detallada (`doc/`)

| Documento | Contenido |
|---|---|
| [`doc/01-server-interfaces.md`](doc/01-server-interfaces.md) | Interfaces del servidor, instalación de `isc-dhcp-server` y error inicial esperado |
| [`doc/02-dhcp-config.md`](doc/02-dhcp-config.md) | Configuración global y de la subred, comprobación de sintaxis y puerto UDP 67 |
| [`doc/03-client-c1.md`](doc/03-client-c1.md) | Concesión dinámica de `c1`, mensajes DHCP en el log y base de datos de concesiones |
| [`doc/04-printer-fixed-ip.md`](doc/04-printer-fixed-ip.md) | Reserva de IP fija por MAC para `printer` |
| [`doc/05-routing-nat.md`](doc/05-routing-nat.md) | IP forwarding, regla NAT y rutas por defecto de los clientes |

## Arranque rápido

```powershell
vagrant validate
vagrant up
vagrant ssh c1 -c "ip a show eth1; ping -c 3 8.8.8.8"
```

---

## Índice de la guía de referencia (Examen)

1. [Conceptos clave de DHCP](#1-conceptos-clave-de-dhcp)
2. [Topología, red y servicios](#2-topología-red-y-servicios)
3. [Estructura del proyecto](#3-estructura-del-proyecto)
4. [Gestión de máquinas con Vagrant](#4-gestión-de-máquinas-con-vagrant)
5. [Instalación del servicio y elección de la interfaz](#5-instalación-del-servicio-y-elección-de-la-interfaz)
6. [Configuración de `dhcpd.conf` (globales y subred)](#6-configuración-de-dhcpdconf-globales-y-subred)
7. [Cliente `c1`: concesión dinámica](#7-cliente-c1-concesión-dinámica)
8. [Cliente `printer`: IP fija por MAC](#8-cliente-printer-ip-fija-por-mac)
9. [Enrutamiento y NAT](#9-enrutamiento-y-nat)
10. [Automatización completa (`server.sh` y `client.sh`)](#10-automatización-completa-serversh-y-clientsh)
11. [Diagnóstico rápido de errores](#11-diagnóstico-rápido-de-errores)
12. [Chuleta de comandos por máquina](#12-chuleta-de-comandos-por-máquina)

---

## 1. Conceptos clave de DHCP

**DHCP** (*Dynamic Host Configuration Protocol*) es un protocolo de la capa de aplicación que permite a los equipos obtener automáticamente su configuración de red: IP, máscara, puerta de enlace, servidores DNS, dominio, etc. Funciona sobre UDP con el modelo cliente-servidor.

| Elemento | Detalle |
|---|---|
| Puerto del servidor | `67/UDP` |
| Puerto del cliente | `68/UDP` |
| Servidor en Linux | ISC DHCP (`isc-dhcp-server`), demonio `dhcpd` |
| Configuración | `/etc/dhcp/dhcpd.conf` |
| Interfaz de escucha | `/etc/default/isc-dhcp-server` (`INTERFACESv4`) |
| Concesiones | `/var/lib/dhcp/dhcpd.leases` |
| Registro | `/var/log/syslog` y `journalctl -u isc-dhcp-server` |

### 1.1. Proceso DORA (obtención de una concesión)

| Paso | Mensaje | Quién lo envía | Qué hace |
|---|---|---|---|
| 1 | `DHCPDISCOVER` | Cliente (broadcast `255.255.255.255`) | Busca servidores DHCP en la red |
| 2 | `DHCPOFFER` | Servidor | Ofrece una IP, máscara, tiempo de concesión… |
| 3 | `DHCPREQUEST` | Cliente (broadcast) | Acepta una de las ofertas |
| 4 | `DHCPACK` / `DHCPNAK` | Servidor | Confirma la concesión o la rechaza |

Otros mensajes: `DHCPRELEASE` (el cliente libera su IP), `DHCPDECLINE` (la IP ofrecida ya está en uso).

### 1.2. Tipos de asignación

* **Dinámica:** el servidor presta una IP de un rango durante un tiempo de concesión (`c1`).
* **Estática (reserva):** el servidor da siempre la misma IP a una MAC concreta (`printer`).
* **Automática:** IP permanente la primera vez (en la práctica, una concesión muy larga).

### 1.3. Tiempo de concesión y renovación

* El cliente intenta renovar al **50 %** del tiempo de concesión y, si no lo consigue, de nuevo al **87,5 %**.
* Si la concesión caduca sin renovarse, el servidor libera la IP.
* Si no hay servidor DHCP, el cliente puede autoasignarse una IP `169.254.x.x` (APIPA en Windows).

### 1.4. Seguridad

DHCP no tiene autenticación, por lo que es vulnerable a servidores falsos (*DHCP spoofing*), agotamiento del rango (denegación de servicio) y ataques de *hombre en medio*. En los switches se protege con **DHCP snooping** (puertos de confianza).

---

## 2. Topología, red y servicios

Tres máquinas virtuales Debian 12 (`debian/bookworm64`). El adaptador `eth0` de cada máquina es el NAT que usa Vagrant para `vagrant ssh`.

```text
        Red pública (aula / casa)
                  │
             eth1 │ DHCP
          ┌───────┴───────┐
          │    server     │  Servidor DHCP, router y NAT
          └───────┬───────┘
             eth2 │ 192.168.57.10/24
                  │
   ───────────────┴───────────────  intnet (192.168.57.0/24)
          │                 │
     eth1 │ DHCP       eth1 │ DHCP (MAC 08:00:27:AA:BB:01)
     ┌────┴────┐       ┌────┴────┐
     │   c1    │       │ printer │
     └─────────┘       └─────────┘
```

| Máquina Vagrant | Hostname | IP en `intnet` | Servicios | Función |
|---|---|---:|---|---|
| `server` | `server` | `192.168.57.10` (fija) | `isc-dhcp-server`, `iptables` | Servidor DHCP, router y NAT |
| `c1` | `c1` | `192.168.57.20` – `192.168.57.50` | Cliente DHCP | Cliente con concesión dinámica |
| `printer` | `printer` | `192.168.57.111` | Cliente DHCP | Cliente con reserva por MAC |

### Datos que reparte el servidor

| Parámetro | Valor |
|---|---|
| Tiempo de concesión por defecto | `86400` s (1 día) |
| Tiempo de concesión máximo | `691200` s (8 días) |
| Dominio | `joseantonio.test` |
| Servidores DNS | `10.0.0.2`, `4.4.4.4` |
| Rango dinámico | `192.168.57.20` – `192.168.57.50` |
| Puerta de enlace | `192.168.57.10` |
| Broadcast | `192.168.57.255` |
| Reserva `printer` | `192.168.57.111`, concesión de 2 horas (`7200` s) |

---

## 3. Estructura del proyecto

```text
dhcp-practica-a/
├── Vagrantfile              # Definición de server, c1 y printer
├── README.md
├── .gitignore               # Excluye .vagrant/
├── server.sh                # Aprovisionamiento del servidor
├── client.sh                # Aprovisionamiento de los clientes
├── config/
│   ├── dhcpd.conf           # -> /etc/dhcp/dhcpd.conf
│   ├── dhcpd.conf.bak       # Copia del fichero original del paquete
│   └── isc-dhcp-server      # -> /etc/default/isc-dhcp-server
└── doc/
    └── ...                  # Evidencias de cada checkpoint (comandos y salidas en texto)
```

> **Regla crítica en Windows:** guarda `server.sh`, `client.sh` y los ficheros de `config/` en **UTF-8 con finales de línea LF**. Con CRLF, bash falla con errores como `$'\r': command not found` y `dhcpd` no entiende el fichero.

---

## 4. Gestión de máquinas con Vagrant

### 4.1. Antes de arrancar

1. En el `Vagrantfile`, cambia `bridge: "eth0"` por el nombre del adaptador de red de tu equipo (por ejemplo `Ethernet` o `enp3s0`).
2. En `server.sh`, pon en `PUBLIC_GW` la puerta de enlace de tu red pública (la del router del aula o de casa, por ejemplo `192.168.1.1`). En Windows la ves con `ipconfig`.

### 4.2. Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.define "server" do |srv|
    srv.vm.hostname = "server"
    srv.vm.network "public_network", bridge: "eth0"   # Adaptador de red del host
    srv.vm.network "private_network",
      ip: "192.168.57.10",
      virtualbox__intnet: "intnet"
    srv.vm.provision "shell", path: "server.sh"
  end

  config.vm.define "c1" do |c1|
    c1.vm.hostname = "c1"
    c1.vm.network "private_network",
      type: "dhcp",
      virtualbox__intnet: "intnet"
    c1.vm.provision "shell", path: "client.sh"
  end

  config.vm.define "printer" do |p|
    p.vm.hostname = "printer"
    p.vm.network "private_network",
      mac: "080027AABB01",
      type: "dhcp",
      virtualbox__intnet: "intnet"
    p.vm.provision "shell", path: "client.sh"
  end
end
```

* `public_network` con `bridge`: adaptador puente a la red física, sin que Vagrant pregunte cuál usar.
* `virtualbox__intnet: "intnet"`: red interna de VirtualBox; las máquinas se ven entre ellas, pero no desde el host.
* `mac: "080027AABB01"`: MAC fija de `printer` (en Vagrant sin `:`; en `dhcpd.conf` con `:`).

### 4.3. Comandos

Desde PowerShell en la raíz del proyecto:

```powershell
vagrant validate            # Validar sintaxis del Vagrantfile
vagrant up                  # Levantar y aprovisionar server, c1 y printer (en ese orden)
vagrant status              # Consultar estado de las VMs
vagrant ssh server          # Conectar por SSH al servidor
vagrant ssh c1              # Conectar por SSH al cliente c1
vagrant ssh printer         # Conectar por SSH a printer
vagrant provision server    # Re-ejecutar solo el aprovisionamiento del servidor
vagrant reload --provision  # Reiniciar y volver a aplicar rutas y NAT
vagrant destroy -f          # Eliminar las máquinas para probar desde cero
```

> El servidor debe arrancar **antes** que los clientes para que estos reciban su IP. `vagrant up` sin argumentos respeta el orden del `Vagrantfile`.

---

## 5. Instalación del servicio y elección de la interfaz

### 5.1. Comprobar las interfaces

```bash
ip a
ip link
```

`eth2` debe tener `192.168.57.10/24` (red `intnet`) y `eth1` una IP de la red pública.

### 5.2. Instalar el servicio

```bash
sudo apt-get update
sudo apt-get install -y isc-dhcp-server
dpkg -l | grep isc-dhcp-server
```

> Tras la instalación el servicio intenta arrancar y **falla**: es lo esperado, porque todavía no hay ninguna declaración `subnet` para la interfaz.

```bash
sudo systemctl status isc-dhcp-server.service
sudo journalctl -xeu isc-dhcp-server.service
```

El log muestra `No subnet declaration for eth2 (192.168.57.10)` y `Not configured to listen on any interfaces!`.

### 5.3. Interfaz de escucha (`/etc/default/isc-dhcp-server`)

```bash
INTERFACESv4="eth2"
INTERFACESv6=""
```

Solo escucha en la red interna: así el servidor no reparte IPs en la red del aula. Si hubiera varias interfaces, se separan con espacios (`"eth1 eth2"`).

### 5.4. Copia de seguridad antes de modificar

```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
```

---

## 6. Configuración de `dhcpd.conf` (globales y subred)

### 6.1. Fichero completo (`config/dhcpd.conf`)

```conf
# Globals
default-lease-time 86400;   # 1 día
max-lease-time 691200;      # 8 días
option domain-name "joseantonio.test";
option domain-name-servers 10.0.0.2, 4.4.4.4;
authoritative;

# Subnet
subnet 192.168.57.0 netmask 255.255.255.0 {
  range 192.168.57.20 192.168.57.50;
  option routers 192.168.57.10;
  option subnet-mask 255.255.255.0;
  option broadcast-address 192.168.57.255;
}

# Printer
host printer {
  hardware ethernet 08:00:27:AA:BB:01;
  fixed-address 192.168.57.111;
  default-lease-time 7200;
}
```

### 6.2. Directivas principales

| Directiva | Significado |
|---|---|
| `default-lease-time` | Concesión por defecto, en segundos, si el cliente no pide otra |
| `max-lease-time` | Concesión máxima que puede conseguir un cliente |
| `option domain-name` | Dominio DNS que recibe el cliente |
| `option domain-name-servers` | Servidores DNS, en orden de preferencia |
| `authoritative` | El servidor responde `DHCPNAK` a peticiones con IPs que no son de su red |
| `subnet … netmask …` | Declara una subred (obligatoria para cada red a la que está conectado y da servicio) |
| `range` | Rango de IPs dinámicas |
| `option routers` | Puerta de enlace |
| `host` + `hardware ethernet` + `fixed-address` | Reserva de IP para una MAC concreta |

> **Prioridad de las opciones:** de lo más global a lo más específico. Un valor dentro de `host` sobrescribe al de `subnet`, y este al global.

### 6.3. Comprobar y arrancar

```bash
sudo dhcpd -t                                     # Comprobar la sintaxis
sudo systemctl restart isc-dhcp-server.service
sudo systemctl status isc-dhcp-server.service     # active (running)
sudo ss -lun                                      # Debe aparecer 0.0.0.0:67
sudo dhcpd -d                                     # (Opcional) ejecutar en primer plano mostrando el log
```

---

## 7. Cliente `c1`: concesión dinámica

### 7.1. Liberar y renovar la IP

```bash
sudo dhclient -r eth1      # Liberar (DHCPRELEASE)
sudo dhclient -v eth1      # Pedir una nueva concesión mostrando el proceso DORA
ip a show eth1
```

Salida esperada de `dhclient -v`:

```text
DHCPDISCOVER on eth1 to 255.255.255.255 port 67 interval 3
DHCPOFFER of 192.168.57.20 from 192.168.57.10
DHCPREQUEST for 192.168.57.20 on eth1 to 255.255.255.255 port 67
DHCPACK of 192.168.57.20 from 192.168.57.10
bound to 192.168.57.20 -- renewal in ... seconds.
```

También se puede reiniciar la interfaz con `sudo ifdown eth1 && sudo ifup eth1`.

### 7.2. Mensajes en el log del servidor

```bash
sudo grep -a dhcpd /var/log/syslog | tail -n 20
```

Deben verse las cuatro líneas `DHCPDISCOVER`, `DHCPOFFER`, `DHCPREQUEST` y `DHCPACK` con la MAC de `c1`.

### 7.3. Base de datos de concesiones

```bash
sudo cat /var/lib/dhcp/dhcpd.leases
```

```text
lease 192.168.57.20 {
  starts 4 2026/10/08 11:00:06;
  ends 5 2026/10/09 11:00:06;
  binding state active;
  hardware ethernet 08:00:27:aa:b4:92;
  client-hostname "c1";
}
```

`ends` es `starts` + 1 día (`default-lease-time 86400`).

---

## 8. Cliente `printer`: IP fija por MAC

### 8.1. Reserva en `dhcpd.conf`

```conf
host printer {
  hardware ethernet 08:00:27:AA:BB:01;
  fixed-address 192.168.57.111;
  default-lease-time 7200;
}
```

* La MAC se escribe con `:` entre cada pareja de dígitos (también para equipos Windows).
* `192.168.57.111` está **fuera** del rango dinámico, así nunca se la dan a otro cliente.
* `default-lease-time 7200` solo afecta a `printer`; el resto de clientes sigue con 1 día.

### 8.2. Comprobar

En el servidor:

```bash
sudo dhcpd -t
sudo systemctl restart isc-dhcp-server.service
```

En `printer`:

```bash
sudo dhclient -r eth1
sudo dhclient -v eth1      # DHCPACK of 192.168.57.111
ip a show eth1
```

En `c1` (sigue recibiendo una IP del rango dinámico):

```bash
ip a show eth1
```

---

## 9. Enrutamiento y NAT

El servidor hace de router entre `intnet` y la red pública, y traduce las IPs privadas (NAT) para que los clientes salgan a Internet.

### 9.1. En el servidor

```bash
# Activar el reenvío de paquetes (ahora y tras reiniciar)
echo "1" | sudo tee /proc/sys/net/ipv4/ip_forward
sudo sed -i 's/^#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf

# NAT: los paquetes de 192.168.57.0/24 salen por eth1 con la IP del servidor
sudo iptables -t nat -A POSTROUTING -s 192.168.57.0/24 -o eth1 -j MASQUERADE

# Ruta por defecto por la red pública en lugar del NAT de Vagrant
sudo ip r del default via 10.0.2.2
sudo ip r add default via 192.168.1.1      # Puerta de enlace de tu red pública
```

| Elemento | Significado |
|---|---|
| `ip_forward = 1` | El kernel reenvía paquetes entre interfaces (actúa como router) |
| `-t nat -A POSTROUTING` | Regla en la tabla NAT, al salir el paquete |
| `-s 192.168.57.0/24 -o eth1` | Solo el tráfico de la red interna que sale por la interfaz pública |
| `MASQUERADE` | Sustituye la IP de origen por la de `eth1` |

### 9.2. En los clientes

```bash
sudo ip r del default via 10.0.2.2
sudo ip r add default via 192.168.57.10
```

### 9.3. Comprobar

En el servidor:

```bash
cat /proc/sys/net/ipv4/ip_forward              # 1
sudo iptables -t nat -L POSTROUTING -n -v      # MASQUERADE  all  --  *  eth1  192.168.57.0/24
ip r                                           # default via <gateway público> dev eth1
```

En `c1` y `printer`:

```bash
ip r                     # default via 192.168.57.10 dev eth1
ping -c 3 8.8.8.8        # Salida a la red pública
ping -c 3 google.com     # Además, resolución DNS
```

> Las rutas y la regla de `iptables` **no son persistentes**. Tras un reinicio se vuelven a aplicar con `vagrant reload --provision` o `vagrant provision`.

---

## 10. Automatización completa (`server.sh` y `client.sh`)

Vagrant monta la carpeta del proyecto en `/vagrant`, por eso los scripts copian los ficheros desde `/vagrant/config/`.

### 10.1. `server.sh`

```bash
#!/bin/bash
# Provisioning of the DHCP server. Runs automatically with "vagrant up server".
set -eux

PUBLIC_IF="eth1"                 # adapter in the public network
INTERNAL_NET="192.168.57.0/24"   # internal network (intnet)
PUBLIC_GW="192.0.2.1"            # REPLACE with the gateway of your public network

export DEBIAN_FRONTEND=noninteractive

# 1. Install the DHCP service (and iptables for the NAT)
apt-get update
apt-get install -y isc-dhcp-server iptables

# 2. Interface where the service listens (INTERFACESv4="eth2")
cp /vagrant/config/isc-dhcp-server /etc/default/isc-dhcp-server

# 3. Backup of the original file and our configuration
[ -f /etc/dhcp/dhcpd.conf.bak ] || cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
cp /vagrant/config/dhcpd.conf /etc/dhcp/dhcpd.conf

# 4. Check the syntax and start the service
dhcpd -t -cf /etc/dhcp/dhcpd.conf
systemctl enable isc-dhcp-server
systemctl restart isc-dhcp-server

# 5. IP forwarding (now and after a reboot)
echo "1" > /proc/sys/net/ipv4/ip_forward
sed -i 's/^#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf

# 6. NAT of the internal network through the public adapter (only once)
iptables -t nat -C POSTROUTING -s "$INTERNAL_NET" -o "$PUBLIC_IF" -j MASQUERADE 2>/dev/null \
  || iptables -t nat -A POSTROUTING -s "$INTERNAL_NET" -o "$PUBLIC_IF" -j MASQUERADE

# 7. Default route through the public network instead of the Vagrant NAT
ip r del default via 10.0.2.2 || true
ip r replace default via "$PUBLIC_GW" dev "$PUBLIC_IF"

ip r
systemctl --no-pager status isc-dhcp-server
```

### 10.2. `client.sh`

```bash
#!/bin/bash
# Provisioning of the clients (c1 and printer). Runs automatically with "vagrant up".
set -eux

SERVER_IP="192.168.57.10"   # the DHCP server is also the router of intnet

# Default route through the server instead of the Vagrant NAT
ip r del default via 10.0.2.2 || true
ip r replace default via "$SERVER_IP" dev eth1

ip a show eth1
ip r
echo "Client ready"
```

### 10.3. Detalles del script

| Elemento | Para qué sirve |
|---|---|
| `set -eux` | `-e` para al primer error, `-u` falla con variables sin definir, `-x` muestra cada comando |
| `DEBIAN_FRONTEND=noninteractive` | `apt-get` no se queda esperando respuestas |
| `[ -f … ] \|\| cp …` | Solo crea el `.bak` la primera vez (no sobrescribe el original al reaprovisionar) |
| `dhcpd -t` | Si la configuración tiene errores, el aprovisionamiento se detiene y lo indica |
| `iptables -C … \|\| iptables -A …` | Comprueba si la regla existe antes de añadirla, para no duplicarla |
| `ip r replace` | Crea la ruta por defecto o la sustituye si ya existe |
| `\|\| true` | Evita que `set -e` pare el script si la ruta a borrar no existe |

### 10.4. Validación limpia desde cero

```powershell
vagrant destroy -f
vagrant up
vagrant ssh server -c "systemctl is-active isc-dhcp-server; sudo cat /var/lib/dhcp/dhcpd.leases"
vagrant ssh c1 -c "ip -br a show eth1; ip r; ping -c 3 8.8.8.8"
vagrant ssh printer -c "ip -br a show eth1; ip r; ping -c 3 8.8.8.8"
```

---

## 11. Diagnóstico rápido de errores

| Síntoma / Error | Causa habitual | Solución inmediata |
|---|---|---|
| `isc-dhcp-server.service: Failed` justo tras instalar | No hay `subnet` para la interfaz de escucha | Es normal; configurar `dhcpd.conf` y reiniciar el servicio |
| `No subnet declaration for eth2` | Falta la declaración `subnet 192.168.57.0` o la IP de `eth2` no es de esa red | Revisar `dhcpd.conf` e `ip a` en el servidor |
| `Not configured to listen on any interfaces!` | `INTERFACESv4` vacío o con un nombre de interfaz que no existe | Poner `INTERFACESv4="eth2"` en `/etc/default/isc-dhcp-server` |
| `dhcpd -t` muestra un error con número de línea | Falta un `;` o una llave `}` en `dhcpd.conf` | Corregir la línea indicada y repetir `dhcpd -t` |
| El cliente se queda en `DHCPDISCOVER` sin respuesta | El servidor no está arrancado o no están en la misma red interna | `vagrant up server` primero; comprobar `virtualbox__intnet: "intnet"` en las tres máquinas |
| El cliente tiene **dos IPs** en `eth1` | Se pidió una concesión nueva sin liberar la anterior | `sudo dhclient -r eth1` antes de `sudo dhclient -v eth1` |
| `printer` no recibe `192.168.57.111` | La MAC del `Vagrantfile` no coincide con la de `dhcpd.conf` | Comparar `ip link show eth1` con `hardware ethernet` |
| Los clientes no hacen ping a `8.8.8.8` | `ip_forward = 0`, falta la regla NAT o la ruta por defecto | Revisar la sección 9.3 y ejecutar `vagrant provision` |
| Ping a `8.8.8.8` funciona pero no a `google.com` | Los DNS `10.0.0.2` / `4.4.4.4` no responden desde tu red | Comprobar con `cat /etc/resolv.conf` y probar `ping` a una IP |
| `$'\r': command not found` al aprovisionar | Scripts guardados con finales de línea CRLF | Guardar `server.sh` y `client.sh` con LF |
| Tras `vagrant reload` no hay Internet en los clientes | Las rutas y la regla NAT no son persistentes | `vagrant reload --provision` |

---

## 12. Chuleta de comandos por máquina

### En Windows (PowerShell)

```powershell
vagrant validate
vagrant up
vagrant status
vagrant provision server
vagrant reload --provision
vagrant destroy -f
```

### En `server`

```bash
# Interfaces y servicio
ip a
sudo systemctl status isc-dhcp-server.service
sudo systemctl restart isc-dhcp-server.service
sudo journalctl -xeu isc-dhcp-server.service

# Configuración
sudo nano /etc/dhcp/dhcpd.conf
cat /etc/default/isc-dhcp-server
sudo dhcpd -t
sudo ss -lun

# Concesiones y log
sudo cat /var/lib/dhcp/dhcpd.leases
sudo grep -a dhcpd /var/log/syslog | tail -n 20

# Enrutamiento y NAT
cat /proc/sys/net/ipv4/ip_forward
sudo iptables -t nat -L POSTROUTING -n -v
ip r
```

### En `c1` y `printer`

```bash
sudo dhclient -r eth1
sudo dhclient -v eth1
ip a show eth1
ip r
ping -c 3 8.8.8.8
ping -c 3 google.com
```
