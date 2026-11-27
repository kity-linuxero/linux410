<a id="inicio"></a>

# Administración de servidores GNU/Linux

## Clase 22: Firewall

Módulo 3: Seguridad Informática sobre Servidores GNU/Linux

---

<a id="index"></a>

### Temas de la clase 22

- [Qué hace un firewall y cómo decide](#que_hace_un_firewall)
- [nftables e iptables, por debajo](#por_debajo_nftables_e_iptables)
- [ufw en Debian](#ufw_en_debian)
- [firewalld en Rocky](#firewalld_en_rocky)
- [Cómo no quedarse afuera y qué pasa al reiniciar](#como_no_quedarse_afuera)
- [Mirar el firewall desde afuera con nc y nmap](#nc_probar_un_puerto)
- [Puertos de los servicios del curso](#puertos_de_los_servicios_del_curso)
- [Seguridad: superficie de ataque y defensa en profundidad](#la_superficie_de_ataque)
- [Actividades prácticas y laboratorios](#labs)

[Exportar a PDF](../clase22.html?print-pdf)

---

<a id="objetivos_de_la_clase"></a>

### Objetivos de la clase

Al finalizar vas a poder:

- Explicar qué decide un firewall de host y qué no puede arreglar.
- Distinguir un puerto descartado de uno rechazado, y reconocerlo con `nc` y `nmap`.
- Dejar un servidor Debian con una regla por default restrictiva usando ufw, con solo lo necesario abierto.
- Abrir y cerrar servicios y puertos en firewalld, y saber qué se pierde si la regla no es permanente.
- Activar un firewall sin quedarte afuera y comprobar el resultado desde otra VM.

---

<a id="lo_que_ya_vimos"></a>

### Lo que ya vimos

- [Clase 4](../clase4.html#/esquema_red): el reenvío de puertos de la NAT de VirtualBox, el 2222 de la laptop al 22 de la VM.
- [Clase 10](../clase10.html#/administrar_un_servicio): administrar un servicio, y la [revisión mínima de un servidor](../clase10.html#/revision_minima_de_un_servidor).
- [Clase 12](../clase12.html#/probar_antes_de_reiniciar): probar antes de reiniciar.
- [Clase 14](../clase14.html#/journalctl): `journalctl`, y cómo buscar [por programa y por texto](../clase14.html#/por_programa_y_por_texto).
- [Clase 17](../clase17.html#/puertos): los puertos, y [qué servicios escuchan](../clase17.html#/que_servicios_escuchan) con `ss`.
- [Laboratorio 19.2](https://github.com/kity-linuxero/linux410-labs/blob/main/lab19/lab19.2.md): abrimos el 8080 en Rocky con `firewall-cmd --add-port`.

> **Nota docente:** todas las anclas con `#/` se comprobaron con grep como `id` de `<section>` en `linux410/clase4.html`, `clase10.html`, `clase12.html`, `clase14.html`, `clase17.html` y `clase18.html`. Los enlaces a las clases 4 y 12 se vuelven a usar más adelante. El Laboratorio 19.2 ya está publicado en `linux410-labs` (así lo enlaza la clase 20). Las clases 19, 20 y 21 aportan puertos que aparecen en la tabla del final: 53, 8080, 2049 y 445. En la clase 21 quedaron afuera el firewall y SELinux para esta clase; SELinux no entra hoy. Cada tema arranca con la idea y después van los comandos. Docker queda fuera de la clase: si preguntan, se dice que no se ve y que no se probó nada de eso con el firewall.

---

<a id="que_hace_un_firewall"></a>

## Qué hace un firewall

---

<a id="un_filtro_en_el_propio_equipo"></a>

### Un filtro en el propio equipo

Un firewall de host mira cada conexión que quiere entrar al equipo y decide si la deja pasar. Decide por tres datos: la dirección de origen, el puerto de destino y el protocolo.

Es como el portero de un edificio: controla quién sube, y no sabe qué hace cada oficina.

- El firewall de host corre en el equipo que protege.
- El firewall de red es un equipo, o una función del router, que filtra lo que pasa entre dos redes.
- No mira qué servicio hay detrás. Si nginx está mal configurado, el firewall lo deja igual de roto.

La NAT de VirtualBox ya filtraba así sin que la llamáramos firewall: desde la laptop solo entra lo que tiene una regla de reenvío, como el 2222 al 22 de la [clase 4](../clase4.html#/esquema_red).

> **Nota docente:** sin comandos; el concepto sale del apunte, tema 1. El ejemplo de la NAT sirve para ubicar la idea y no es una prueba de esta preparación. Un firewall de red (el del router, por ejemplo) no se practica.

---

<a id="la_superficie_de_ataque"></a>

### La superficie de ataque

Cada servicio que escucha es una puerta. `ss -tulpn` es la lista de puertas:

```text
$ sudo ss -tulpn
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
udp   UNCONN 0      0          127.0.0.1:323       0.0.0.0:*    users:(("chronyd",pid=760,fd=5))
tcp   LISTEN 0      128          0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=838,fd=7))
```

Primero se apagan los servicios que no hacen falta, como en la [revisión mínima de la clase 10](../clase10.html#/revision_minima_de_un_servidor). El firewall cuida las puertas que quedan.

`ss` mira desde adentro qué escucha. Más adelante, `nmap` va a mirar desde afuera qué se ve.

> **Nota docente:** salida de Rocky (registro `debian-estado-inicial-2026-11-26.txt`, el `ss` de Rocky), recortada: se sacaron las líneas de IPv6 y se agregó el espacio que falta entre `Port` y `Process` en el encabezado. Debian sin firewall mostró solo `sshd` en el 22 y los clientes DHCP (`dhcpcd`) en UDP 68 y 546. Si un servicio no tiene por qué estar en la red, se lo hace escuchar solo en `127.0.0.1`, como en la [clase 17](../clase17.html#/local_o_todas_las_interfaces); el firewall es otra capa, no la reemplaza.

---

<a id="cadenas_input_output_y_forward"></a>

### Cadenas: INPUT, OUTPUT y FORWARD

Un paquete recorre una lista de reglas distinta según adónde va. Cada lista se llama cadena (*chain*):

- INPUT: lo que llega al equipo. Es la que importa hoy.
- OUTPUT: lo que sale del equipo. Casi siempre se deja pasar, y acá solo la nombramos.
- FORWARD: lo que pasa de una placa a otra, como hace un router. No lo usamos.

Cada cadena tiene sus reglas y su regla por default, que se aplica cuando ninguna regla coincide.

> **Nota docente:** conceptual, sin comandos. Los nombres en mayúscula son los de iptables, y son los que aparecen en `iptables -L` y en los tutoriales; nftables los escribe en minúscula como *hooks* (`hook input`), y firewalld arma su propia cadena `filter_INPUT`. ufw trae de fábrica `Default: deny (incoming), allow (outgoing), disabled (routed)` (se ve más adelante). Filtrar la salida existe y se usa en servidores muy cerrados; probar `ufw default deny outgoing` sin cuidado deja al equipo sin DNS ni actualizaciones (sin probar), y por eso no se practica.

---

<a id="las_partes_de_una_regla"></a>

### Las partes de una regla

![Una regla del firewall en seis partes: cadena INPUT, origen 192.168.50.20, destino este equipo, protocolo tcp, puerto 80 y acción ACCEPT. Se lee: lo que entra al equipo desde 192.168.50.20, por tcp al puerto 80, se acepta. Abajo, el comando de ufw que la crea: ufw allow from 192.168.50.20 to any port 80 proto tcp](img/c22/anatomia-regla.svg)

Una regla dice en qué cadena va, a qué paquetes se aplica (origen, destino, protocolo, puerto) y qué se hace con ellos (la acción).

> **Nota docente:** diagrama propio, en claro (`img/c22/anatomia-regla.svg`) y oscuro (`img/c22/anatomia-regla-oscuro.svg`). La regla es real: se creó con `ufw allow from 192.168.50.20 to any port 80 proto tcp` y `iptables -S ufw-user-input` la mostró como `-A ufw-user-input -s 192.168.50.20/32 -p tcp -m tcp --dport 80 -j ACCEPT` (`debian-iptables-nft-2026-11-26.txt`); ufw la cuelga de su cadena `ufw-user-input`, que se recorre desde INPUT. Las acciones que se ven en la clase son ACCEPT (dejar pasar), DROP (descartar) y REJECT (rechazar). La misma regla vuelve en la diapositiva de iptables.

---

<a id="las_reglas_se_leen_en_orden"></a>

### Las reglas se leen en orden

![La cadena INPUT con cuatro reglas en orden: 1, conexión establecida, ACCEPT; 2, tcp puerto 22, ACCEPT; 3, tcp puerto 80, ACCEPT; 4, tcp puerto 8080, REJECT; y abajo, si ninguna coincide, la regla por default DROP. El paquete A, tcp al puerto 80, baja hasta la regla 3 y entra. El paquete B, tcp al puerto 8081, no coincide con ninguna y la regla por default lo descarta](img/c22/orden-reglas.svg)

El firewall compara cada paquete con las reglas, de arriba abajo, y aplica la primera que coincide. Si ninguna coincide, manda la regla por default. Una regla por default restrictiva dice: lo que no se permitió, no pasa.

La primera regla deja pasar las conexiones ya establecidas: si el equipo abrió una conexión, la respuesta tiene que poder entrar.

> **Nota docente:** diagrama propio, en claro (`img/c22/orden-reglas.svg`) y oscuro (`img/c22/orden-reglas-oscuro.svg`). Las reglas son las de la prueba en Debian con ufw: 22 y 80 permitidos, 8080 con `ufw reject` y 8081 sin regla; `nc` desde Rocky dio `Connected` al 80 y `TIMEOUT` al 8081 (`nc-2026-11-26.txt`). Es una simplificación: en ufw la regla de conexión establecida está en `ufw-before-input` y las del usuario en `ufw-user-input`, pero el orden es ese, y la regla por default de INPUT es `DROP`. Una sesión SSH que ya estaba abierta sigue andando al activar el firewall por la regla 1. Las cadenas se leen en nftables, en la nota de «nftables: lo que corre por debajo». Tráfico establecido: en Debian con ufw la regla es `ct state related,established ... accept` en `ufw-before-input` (`debian-nft-ufw-2026-11-26.txt`); en Rocky, `ct state { established, related } accept` en `filter_INPUT` (`rocky-nft-2026-11-26.txt`). La sesión que siguió viva se probó en `debian-ufw-2026-11-26.txt` y se retoma en «Cómo no quedarse afuera».

---

<a id="descartar_o_rechazar"></a>

### Descartar o rechazar

Cuando el firewall frena una conexión, puede hacerlo de dos maneras:

- Descartar (*drop*): tira el paquete y no contesta. Del otro lado la conexión espera hasta que vence el tiempo.
- Rechazar (*reject*): contesta que no. Del otro lado el error es inmediato.

Desde Rocky, contra Debian con ufw (el 8081 con `ufw deny`, el 8080 con `ufw reject`):

```text
$ curl -sS -m 5 http://debian:8081/
curl: (28) Connection timed out after 5001 milliseconds
$ curl -sS -m 5 http://debian:8080/
curl: (7) Failed to connect to debian port 8080: Conexión rehusada
```

El primero tardó cinco segundos y el segundo falló al instante.

> **Nota docente:** salidas de `debian-servicio-web-2026-11-26.txt`, pasos 4 y 5 (el 8081 con `ufw deny 8081/tcp`; sin regla pasa lo mismo, también rc 28). `-m 5` corta a los 5 segundos. El `reject` tardó 6 ms y devolvió rc 7; el `deny`, 5,008 s y rc 28. ufw rechaza los TCP con un `reset`, y por eso de afuera se ve igual que un puerto sin servicio (sin ningún firewall, `curl http://debian:8080/` también dio `Conexión rehusada`). La regla por default de ufw descarta (`Chain INPUT (policy DROP ...)`, `debian-iptables-nft-2026-11-26.txt`). Cambiarla con `ufw default reject incoming` es dato de la documentación (sin probar).

---

<a id="por_debajo_nftables_e_iptables"></a>

## Por debajo: nftables e iptables

---

<a id="nftables_lo_que_corre_por_debajo"></a>

### nftables: lo que corre por debajo

nftables es el sistema de filtrado del kernel de Linux. ufw y firewalld escriben ahí las reglas que les pedimos.

Para el curso alcanza con leerlo: `nft list` muestra lo que hay realmente cargado. No escribimos reglas nft a mano.

Con firewalld en Rocky hay una tabla propia. Con ufw en Debian, las tablas son las de `iptables`, que veremos enseguida:

```text
$ sudo nft list tables      (Rocky)
table inet firewalld

$ sudo nft list tables      (Debian, con ufw)
table ip filter
table ip6 filter
```

> **Nota docente:** salidas de `rocky-firewalld-2026-11-26.txt` (última parte del primer `nft list`) y de `debian-nft-ufw-2026-11-26.txt`. Los textos entre paréntesis y la línea en blanco son agregados para la diapositiva. Los avisos `# Warning` salen por el canal de errores y el registro los muestra juntos. Sin firewall, `sudo nft list ruleset` en Debian no imprime nada (0 líneas, `debian-estado-inicial-2026-11-26.txt`). El ruleset completo tiene 389 líneas en Debian con ufw y 345 en Rocky: no se abre entero, se lee por cadenas. Cadena de entrada de firewalld, si hace falta mostrarla (Rocky, `rocky-nft-2026-11-26.txt`, recortada: sin `table inet firewalld {` ni la llave final): `sudo nft list chain inet firewalld filter_INPUT` da `type filter hook input priority filter + 10; policy accept;`, `ct state { established, related } accept`, `ct status dnat accept`, `iifname "lo" accept`, `ct state invalid drop`, `jump filter_INPUT_ZONES` y, al final, `reject with icmpx admin-prohibited`. La primera regla es la del tráfico establecido; `jump filter_INPUT_ZONES` va a las reglas de la zona de cada placa; lo que nadie permitió llega a la última línea y se rechaza. La regla por default de la cadena dice `accept`, pero esa última regla rechaza todo lo no permitido antes. Ese rechazo es un ICMP «administrativamente prohibido»: desde Debian, `curl` falla al instante (`Could not connect to server`) y `nc -vz -w 3 rocky 80` dice `No route to host` (`rocky-servicio-web-2026-11-26.txt`). El Laboratorio 19.2 dice que firewalld «descarta»; por la red interna rechaza, y esa frase del laboratorio queda por revisar. En ufw, la regla por default es `DROP`. `ct state` es el estado de la conexión; `iifname "lo"` es la interfaz local. No hace falta explicar cada línea. Las reglas de la zona `public` están en `filter_IN_public_allow`: `tcp dport 22 accept`, `ip6 daddr fe80::/64 udp dport 546 accept` y `tcp dport 9090 accept` (ssh, dhcpv6-client y cockpit); después de `firewall-cmd --add-service=http` se suma `tcp dport 80 accept` (`rocky-nft-2026-11-26.txt`, `rocky-firewalld-2026-11-26.txt`). Sirve si alguien pregunta qué hace firewalld por debajo.

---

<a id="iptables_lo_mismo_a_mano"></a>

### iptables: lo mismo, a mano

iptables es la herramienta anterior. Su sintaxis aparece todavía en tutoriales, foros y servidores viejos. ufw escribe esas reglas por nosotros.

Abrir el 80 con ufw:

```text
$ sudo ufw allow 80/tcp
```

Lo mismo con iptables, una regla para IPv4 y otra para IPv6:

```text
$ sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
$ sudo ip6tables -A INPUT -p tcp --dport 80 -j ACCEPT
```

- `-A INPUT`: agregar al final de la cadena INPUT.
- `-p tcp --dport 80`: el protocolo y el puerto de destino.
- `-j ACCEPT`: la acción.

ufw además arma la regla por default, la del tráfico establecido y se encarga de que todo vuelva al reiniciar.

> **Nota docente:** única diapositiva de iptables, acordada; se recortó a una comparación (2026-11-26). La línea de iptables puro se probó en Debian sin ufw (`iptables-puro-2026-11-26.txt`): las dos órdenes no imprimen nada y `sudo iptables -S INPUT` mostró `-A INPUT -p tcp -m tcp --dport 80 -j ACCEPT` (igual con `ip6tables`); se borraron con `-D`. En Debian 13 `iptables` es `iptables-nft`: `sudo iptables -V` dio `iptables v1.8.11 (nf_tables)` (`debian-iptables-nft-2026-11-26.txt`). Lo que ufw escribió de verdad para `allow 80/tcp` fue `-A ufw-user-input -p tcp -m tcp --dport 80 -j ACCEPT`, en su propia cadena, que se recorre desde INPUT; `-m tcp` lo agrega ufw solo. Con ufw, la regla se cargó dos veces (`Rule added` y `Rule added (v6)`), y después del reinicio de Debian las reglas seguían (`debian-reinicio-2026-11-26.txt`). Que las reglas de iptables escritas a mano se pierden al reiniciar si no se guardan (`iptables-save`, `netfilter-persistent`) es dato de la documentación (sin probar). En Rocky, con firewalld activo, `sudo iptables -S` muestra solo las tres reglas por default (`-P`) en `ACCEPT`, porque firewalld escribe en su propia tabla (`rocky-nft-2026-11-26.txt`). Mezclar reglas a mano con ufw o firewalld pone dos administradores sobre lo mismo (sin probar).

---

<a id="ufw_en_debian"></a>

## ufw en Debian

---

<a id="ufw_una_capa_simple"></a>

### ufw: una capa simple

ufw (*Uncomplicated Firewall*) es una capa simple sobre las reglas de iptables. Le decís «dejá entrar el 22» y él escribe las reglas. Es lo habitual en Debian y Ubuntu.

Debian no trae firewall activo. Se instala ufw (siempre con `sudo`):

```text
$ sudo apt install ufw
$ sudo ufw status
Status: inactive
```

Instalarlo no activa nada: el servicio queda habilitado, pero el firewall sigue apagado.

> **Nota docente:** instalación probada: `ufw` 0.36.2-9, un solo paquete, 169 kB de descarga y 859 kB instalados (`debian-ufw-2026-11-26.txt`). Sin `sudo`, `ufw status` dio `bash: ufw: orden no encontrada`, porque `/usr/sbin` no está en el `PATH` de un usuario común: dato para el laboratorio. Debian 13 ya traía `iptables`; si el paquete lo arrastra en una instalación sin `iptables` es dato de la documentación (sin probar). `/etc/default/ufw` trae `IPV6=yes`, y por eso cada regla se carga dos veces y aparece una línea `(v6)`. La salida de `apt install` no se muestra.

---

<a id="regla_por_default_y_ssh_primero"></a>

### Regla por default y SSH primero

Primero la regla por default, después SSH, y recién al final se activa:

```text
$ sudo ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)
$ sudo ufw default allow outgoing
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
$ sudo ufw allow ssh
Rules updated
Rules updated (v6)
```

`allow ssh` queda como `22/tcp`: ufw busca el nombre en `/etc/services`. Es lo mismo que `ufw allow 22/tcp`.

Con el firewall todavía inactivo, `ufw show added` lista lo que cargamos.

> **Nota docente:** salidas de `debian-ufw-2026-11-26.txt`. Con el firewall inactivo, los dos `default` no cambian nada todavía, y esos eran ya los valores de fábrica. `sudo ufw show added` dio `Added user rules (see 'ufw status' for running firewall):` y `ufw allow 22/tcp`; se muestra en la diapositiva «Cómo no quedarse afuera». `ufw app list` ofrece perfiles (`ufw app info "Nginx HTTP"` dio `Port: 80/tcp`), pero `allow http` y `allow "Nginx HTTP"` no se ejecutaron (sin probar).

---

<a id="activar_el_firewall_y_ver_el_estado"></a>

### Activar el firewall y ver el estado

```text
$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
$ sudo ufw status verbose
Status: active
...
Default: deny (incoming), allow (outgoing), disabled (routed)
...
To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

- ufw avisa porque activarlo puede cortar una sesión SSH. Sin respuesta, termina con `Aborted`.
- `enable` lo deja activo en el próximo arranque.
- `Default` es la regla por default; `(v6)` es la misma regla para IPv6.
- Lo que no figura en la lista, no entra. Conviene mirar `ufw status` después de cada cambio.

> **Nota docente:** en el registro se contestó con `echo y | sudo ufw enable`, y la salida es esa; en terminal se escribe `y` a mano. Sin terminal y sin respuesta imprimió el aviso y `Aborted`, y el firewall siguió inactivo (`debian-ufw-2026-11-26.txt`). La sesión SSH que estaba abierta (un bucle con `date` cada segundo) siguió recibiendo datos después del `enable`, y una conexión nueva entró. Se retoma en «Cómo no quedarse afuera». `status verbose` de `debian-ufw-2026-11-26.txt`, con los espacios finales de las columnas `From` sacados y recortado con `...`: faltan las líneas `Logging: on (low)` y `New profiles: skip`. Con `status` a secas la columna dice `ALLOW`; con `verbose` o `numbered`, `ALLOW IN`. `sudo ufw status numbered` numera las reglas (las de IPv4 primero y las `(v6)` después): se usa al borrar por número.

---

<a id="abrir_rechazar_y_borrar"></a>

### Abrir, rechazar y borrar

```text
$ sudo ufw allow 80/tcp
Rule added
Rule added (v6)
$ sudo ufw reject 8080/tcp
Rule added
Rule added (v6)
$ sudo ufw delete reject 8080/tcp
Rule deleted
Rule deleted (v6)
```

- `allow` deja pasar, `deny` descarta y `reject` rechaza.
- Para borrar, se repite el comando con el que se agregó, con `delete` delante.
- También se borra por número (`ufw delete 4`), pero el número cambia con cada borrado y la regla `(v6)` queda.

> **Nota docente:** salidas de `debian-ufw-2026-11-26.txt` y `debian-servicio-web-2026-11-26.txt`. El `ufw delete reject 8080/tcp` salió sin preguntar. Borrar por número (`echo y | sudo ufw delete 4`) mostró `Deleting:` con la regla `deny 8081/tcp` y preguntó `Proceed with operation (y|n)?`; la regla `(v6)` del 8081 quedó, y un `ufw delete deny 8081/tcp` posterior dio `Could not delete non-existent rule` para IPv4. `ufw delete allow 9999/tcp` dio `Could not delete non-existent rule` y la versión `(v6)`. `deny` y `reject` se compararon en la diapositiva «Descartar o rechazar».

---

<a id="limit_frenar_los_intentos_repetidos"></a>

### limit: frenar los intentos repetidos

`ufw limit ssh` permite SSH, pero frena a quien abre demasiadas conexiones seguidas:

```text
$ sudo ufw limit ssh
Rule updated
Rule updated (v6)
```

Reemplaza a la regla `allow` del 22. En `ufw status`, la columna dice `LIMIT IN`.

El criterio de ufw: seis conexiones nuevas en 30 segundos desde la misma dirección. A la sexta, la conexión se rechaza:

```text
$ ssh cristian@debian
ssh: connect to host debian port 22: Connection refused
```

Es la idea de frenar la fuerza bruta. fail2ban hace algo parecido con más inteligencia, mirando los logs, pero hoy solo lo nombramos.

> **Nota docente:** salidas de `debian-ufw-limit-2026-11-26.txt`. El `ssh` de la diapositiva fue un comando con opciones (`-o BatchMode=yes -o StrictHostKeyChecking=no -o ConnectTimeout=5`) y `true` al final; se simplificó para la proyección, y el mensaje es el real. Desde Rocky, ocho conexiones seguidas al 22: las cinco primeras entraron y desde la sexta, `Conexión rehusada`. En `iptables -S ufw-user-input` se ve el contador por origen (`-m recent --update --seconds 30 --hitcount 6`) y el salto a `ufw-user-limit`. fail2ban no se instaló ni se probó; su clase salió del curso. Después se volvió a `ufw allow ssh`, que reemplazó la regla. Registro de lo que bloquea (ya no es diapositiva), `debian-ufw-log-2026-11-26.txt`: ufw registra lo que bloquea; en esta Debian no hay `rsyslog`, así que los mensajes van al log del kernel y se leen con el journal, como en la [clase 14](../clase14.html#/por_programa_y_por_texto). `sudo journalctl -k | grep "UFW BLOCK"` dio `nov 26 14:19:36 lab2-vm kernel: [UFW BLOCK] IN=enp0s8 OUT= SRC=192.168.50.20 DST=192.168.50.10 ... DPT=3306 SYN`; se lee: entró por `enp0s8`, desde Rocky, al puerto 3306, y se bloqueó. La línea está recortada: se sacaron `TTL`, `DF`, `PROTO`, `SPT` y los campos `MAC`, `LEN`, `TOS`, `PREC`, `ID`, `WINDOW`, `RES` y `URGP` (se reemplazaron por `...` donde quedó el hueco). El registro tiene límite de velocidad: sirve para ver que algo pasó, no para contar intentos. En la prueba, tras unos escaneos de `nmap` de mil puertos, `journalctl -k` tenía 19 líneas `UFW BLOCK`, no miles, por el límite de la regla `LOG` (`limit rate 3/minute burst 10`). `ufw logging` sin nivel da `ERROR: Invalid syntax`; los niveles que se probaron son `off`, `on`, `medium` y `low` (por omisión `low`). En el registro se usó `journalctl` con `--no-pager`.

---

<a id="consultas"></a>

### Consultas

Repaso de lo que vimos:

- Qué decide un firewall de host. Reglas en orden
- drop y reject. Ejemplo con `curl`
- nftables por debajo, con `nft list`, e iptables
- ufw: regla por default y `allow ssh` antes de `enable`
- `status verbose`, `allow`, `deny`, `reject` y `delete`
- `limit`, fail2ban

---

<a id="firewalld_en_rocky"></a>

## firewalld en Rocky

---

<a id="firewalld_zonas_servicios_y_puertos"></a>

### firewalld: zonas, servicios y puertos

firewalld es el administrador de firewall que trae Rocky y la familia Red Hat. Por debajo usa nftables, como vimos. En lugar de una lista plana de reglas, las agrupa en zonas.

- Zona: un conjunto de reglas con un nombre. Cada placa de red pertenece a una. `public` es la de fábrica; `block` rechaza todo, `drop` descarta todo y `trusted` deja pasar todo.
- Servicio: un nombre que equivale a uno o más puertos: `http` es `80/tcp`, `ssh` es `22/tcp` y `cockpit` es `9090/tcp`.
- Puerto: un número y un protocolo, como `8080/tcp`.

```text
$ sudo firewall-cmd --get-zones
block dmz drop external home internal nm-shared public trusted work
$ sudo firewall-cmd --info-service=http
http
  ports: 80/tcp
  ...
```

> **Nota docente:** conceptual. El backend es `nftables` (`FirewallBackend=nftables`, `rocky-firewalld-2026-11-26.txt`). firewalld está `enabled` y `active` en la OVA, versión 1.3.4. salidas de `rocky-firewalld-2026-11-26.txt`; `--info-service` recortado (siguen `protocols`, `source-ports`, `modules`, `destination`, `includes` y `helpers`, vacíos). El `target` de cada zona sale de `--list-all-zones` en el mismo registro: `block` es `%%REJECT%%`, `drop` es `DROP` y `trusted` es `ACCEPT`. `--get-services` lista 225 servicios. Sin probar: cambiar la zona de una placa (`--change-interface`) y la zona por omisión.

---

<a id="lo_que_trae_de_fabrica"></a>

### Lo que trae de fábrica

```text
$ sudo firewall-cmd --state
running
$ sudo firewall-cmd --get-active-zones
public
  interfaces: enp0s3 enp0s8
$ sudo firewall-cmd --list-all
public (active)
  target: default
  interfaces: enp0s3 enp0s8
  services: cockpit dhcpv6-client ssh
  ports:
  ...
```

Las dos placas, la NAT y la red interna, están en la zona `public`. La zona deja pasar `ssh`, `cockpit` y `dhcpv6-client`.

Todo lo demás se rechaza.

> **Nota docente:** salidas de `rocky-firewalld-2026-11-26.txt`; el `list-all` está recortado (faltan `icmp-block-inversion`, `sources`, `protocols`, `forward`, `masquerade`, `forward-ports`, `source-ports`, `icmp-blocks` y `rich rules`). `cockpit` está permitido y el paquete no está instalado en esta VM (`rpm -q cockpit` dice que no): `nmap` ve el 9090 `closed` y no `filtered`. El archivo de la zona, `/etc/firewalld/zones/public.xml`, es XML y solo lo lee root; no se edita a mano.

---

<a id="en_ejecucion_o_permanente"></a>

### En ejecución o permanente

firewalld guarda dos estados:

- En ejecución: lo que filtra ahora.
- Permanente: lo que se carga en el próximo arranque o con `--reload`.

Un comando sin `--permanent` toca el primero. Con `--permanent` toca el segundo y no cambia lo que filtra ahora. Qué pasa con el servicio `http`:

| Comando | En ejecución | Permanente |
| --- | --- | --- |
| `firewall-cmd --add-service=http` | con `http` | sin `http` |
| `firewall-cmd --reload` | sin `http` (se perdió) | sin `http` |
| `firewall-cmd --permanent --add-service=http` | sin `http` (todavía no) | con `http` |
| `firewall-cmd --reload` | con `http` | con `http` |

Cada comando contesta `success`.

Es lo que hicimos con el 8080 en el [Laboratorio 19.2](https://github.com/kity-linuxero/linux410-labs/blob/main/lab19/lab19.2.md): sin `--permanent`, para que no quede nada olvidado.

> **Nota docente:** la tabla se acortó a los cuatro pasos que enseñan, de la tabla completa de `rocky-firewalld-2026-11-26.txt` (el resto era sacar el servicio de la misma manera). Las celdas resumen lo que mostró `--list-services` y `--permanent --list-services` en cada paso; la lista completa en ejecución era `cockpit dhcpv6-client http ssh` o `cockpit dhcpv6-client ssh`. Los comandos de la tabla llevan `sudo` en el registro. Con el curl desde Debian se vio lo mismo: `200` con el servicio abierto, `rc 7` tras el `--reload` sin `--permanent`, y `200` de nuevo tras `--permanent` y `--reload` (`rocky-servicio-web-2026-11-26.txt`). Un nombre mal escrito da `Error: INVALID_SERVICE: httpp` con rc 101. Laboratorio 19.2 (ya no es diapositiva), `rocky-firewalld-2026-11-26.txt`: se abrió el 8080 en Rocky con `sudo firewall-cmd --add-port=8080/tcp` (`success`) y `sudo firewall-cmd --list-ports` dio `8080/tcp`; en el registro los dos comandos se corrieron junto con otros. Sin `--permanent`, el puerto valía hasta el próximo `--reload` o reinicio, que para un laboratorio es lo que se quiere. Con `--permanent`, la regla queda guardada, pero hace falta `--reload` para que valga ya. `firewall-cmd --runtime-to-permanent` guarda todo lo que está en ejecución, incluso lo que se sacó: mirar `--list-all` antes de usarlo. Probado: con `http` permanente y el 8080 solo en ejecución, se sacó `http` y se agregó el 8080 sin `--permanent`; después del comando la lista permanente quedó con `cockpit dhcpv6-client ssh` y `8080/tcp`, es decir, `http` desapareció también de lo permanente. El Laboratorio 19.2 dice que firewalld «descarta» y que se ve completo en esta clase: por la red interna rechaza (ver la nota de «nftables: lo que corre por debajo»). Esa frase del laboratorio hay que revisarla.

---

<a id="probar_y_no_quedarse_afuera"></a>

## Probar y no quedarse afuera

---

<a id="como_no_quedarse_afuera"></a>

### Cómo no quedarse afuera

Un firewall mal activado puede cortar la conexión con la que lo administrás. El orden de trabajo sale de ahí:

1. Permitir primero el acceso por SSH.
2. Revisar la lista de reglas.
3. Activar la regla por default restrictiva.
4. Abrir una sesión nueva, en otra terminal, y comprobar que entra.
5. Recién entonces cerrar la sesión que estaba abierta.

La lista, con ufw, antes de activar (en firewalld, `firewall-cmd --list-all`):

```text
$ sudo ufw show added
Added user rules (see 'ufw status' for running firewall):
ufw allow 22/tcp
```

Una sesión abierta no prueba nada, porque sigue por la regla de tráfico establecido. La prueba es una conexión nueva: con ufw recién activado, `who` mostró las dos sesiones, ambas desde `10.0.2.2`, la NAT de VirtualBox ([clase 4](../clase4.html#/esquema_red)).

Si igual te quedás afuera, la consola de VirtualBox no usa la red ([clase 18](../clase18.html#/comprobar_y_recargar)). Desde ahí, en Debian: `sudo ufw disable`.

> **Nota docente:** el orden sale del apunte, tema 6. `ufw show added` es de `debian-ufw-2026-11-26.txt`, con el firewall todavía inactivo. En Debian se probó el orden completo: regla por default, `allow ssh`, `enable`, sesión nueva. El bloqueo real por activar sin la regla de SSH no se probó (sin probar). La idea del orden se parece a la de la [clase 12](../clase12.html#/probar_antes_de_reiniciar): probar antes de dar algo por hecho. La sesión nueva (ya no es diapositiva aparte): `who` de `debian-ufw-2026-11-26.txt`, con dos líneas iguales `cristian sshd 2026-11-26 14:17 (10.0.2.2)`. `sudo ufw disable` contestó `Firewall stopped and disabled on system startup` y se probó por SSH, no por la consola. La recuperación por la consola de VirtualBox (sin probar), el bloqueo real y la recuperación en Rocky (sin probar) quedan sin comprobar; si hace falta mostrarlo en clase, conviene probarlo antes en una VM con instantánea. Una regla de SSH solo para la red interna (`192.168.50.0/24`) dejaría afuera a quien entra por la NAT (sin probar, sale de lo que muestra `who`). En un servidor real no hay consola de VirtualBox; muchos proveedores en la nube dan una consola web.

---

<a id="que_pasa_al_reiniciar"></a>

### Qué pasa al reiniciar

Lo que no se guardó se pierde. Las dos herramientas guardan distinto.

Debian, después de reiniciar con ufw activo y las reglas de 22 y 80:

```text
$ systemctl is-enabled ufw
enabled
$ sudo ufw status verbose
Status: active
...
```

Rocky: lo permanente vuelve y lo que estaba solo en ejecución se pierde.

|  | En ejecución | Permanente |
| --- | --- | --- |
| Antes | servicio `http` | puerto `8080/tcp` |
| Después | puerto `8080/tcp` | puerto `8080/tcp` |

El firewall y el servicio se guardan por separado: nginx no arrancó solo hasta que lo habilitamos con `systemctl enable`.

> **Nota docente:** Debian de `debian-reinicio-2026-11-26.txt`: `ufw status verbose` mostró `Status: active` con las reglas de 22 y 80 y sus pares `(v6)` (recortado a la primera línea). Antes del reinicio, con el firewall activado a mano, `systemctl is-active ufw` decía `inactive`; después, `active`. Puede confundir a quien mire `systemctl` y no `ufw status`. En Debian, `nginx` se habilita solo al instalarlo; la dirección de `enp0s8` se perdió porque se había puesto con `ip`: no es del firewall, pero explica por qué en el laboratorio hay que volver a ponerla después de reiniciar. Rocky de `rocky-reinicio-2026-11-26.txt`: antes del reinicio `http` solo en ejecución y `8080/tcp` permanente; la tabla resume las listas de servicios y de puertos. `nginx` en Rocky se instala `disabled`: sin `systemctl enable nginx` no habría arrancado.

---

<a id="nc_probar_un_puerto"></a>

### nc: probar un puerto

Probar un firewall es mirarlo desde afuera, como lo ve cualquier otro equipo de la red. Lo más simple es `nc` (netcat): intenta conectarse a un puerto y dice qué pasó.

Desde Rocky, contra Debian con ufw activo:

```text
$ nc -vz -w 3 debian 22
Ncat: Connected to 192.168.50.10:22.
$ nc -vz -w 3 debian 8080
Ncat: Connection refused.
$ nc -vz -w 3 debian 8081
Ncat: TIMEOUT.
```

- `-z` solo prueba la conexión, `-v` muestra el resultado y `-w 3` espera hasta tres segundos.
- `Connected`: hay un servicio y el firewall lo deja pasar.
- `Connection refused`: rechazo inmediato. El 8080 tiene `ufw reject`; un puerto sin servicio da lo mismo.
- `TIMEOUT`: nadie contestó. El 8081 no tiene regla y ufw lo descartó.

> **Nota docente:** salidas de `nc-2026-11-26.txt`, recortadas: cada corrida empieza con `Ncat: Version 7.92 ( https://nmap.org/ncat )`, y la que conecta suma `Ncat: 0 bytes sent, 0 bytes received in 0.02 seconds.`. Tiempos: 0,022 s el 22, 0,015 s el 8080 (rc 1) y 3,017 s el 8081 (rc 1); el 80 sin regla también dio `TIMEOUT` a los 3 s, y tras `ufw allow 80/tcp`, `Connected`. Con ufw inactivo, el 8080 sin servicio dio `Connection refused` en 0,021 s. En Rocky no viene `nc`: se instala con `sudo dnf install nmap-ncat` (3 paquetes, 856 kB de descarga) y es `ncat`, del proyecto nmap; si se instala `nmap`, ya viene. Debian trae de fábrica `netcat-traditional` 1.10, con otro formato. Desde Debian contra el firewalld de Rocky: `rocky [192.168.50.20] 22 (ssh) open`, `rocky [192.168.50.20] 80 (http) : No route to host` (el rechazo de firewalld con ICMP, al instante) y `rocky [192.168.50.20] 9090 (?) : Connection refused` (permitido y sin servicio). En la prueba, `apt install` dio 404 hasta correr `sudo apt update`, porque los índices de la instantánea estaban viejos: dato para el laboratorio.

---

<a id="nmap_que_se_ve_desde_afuera"></a>

### nmap: qué se ve desde afuera

nmap es un escáner de puertos libre. Le das un equipo y prueba conectarse a sus puertos, por default a los mil más usados, y te dice cuáles contestan. Lo usan los administradores para revisar sus propios servidores, y también quien busca una puerta abierta para entrar. Por eso solo se usa contra equipos propios.

`nc` prueba un puerto por vez; nmap prueba muchos de una vez.

- `ss` dice qué escucha, desde adentro.
- `nmap` dice qué contesta, desde afuera.

`nmap` clasifica cada puerto en tres estados:

- `open`: hay un servicio que contesta.
- `closed`: el equipo contesta, pero ahí no hay servicio.
- `filtered`: no se sabe, porque algo en el camino, un firewall, no deja ver.

Se instala con `sudo apt install nmap` en Debian y con `sudo dnf install nmap` en Rocky.

> **Nota docente:** instalaciones probadas (`paquetes-2026-11-26.txt`): en Debian, `nmap` 7.95 y 6 paquetes, 6.839 kB de descarga; en Rocky, `nmap` 7.92 y 4 paquetes, 6,3 MB de descarga. Todos los escaneos de la clase se hicieron dentro de la red interna, desde la otra VM. «Solo contra equipos propios» es advertencia de uso, no una prueba. Nmap (*Network Mapper*) es software libre, de Gordon Lyon, desde 1997.

---

<a id="nmap_con_reason"></a>

### nmap con --reason

Desde Rocky, contra Debian con ufw. El 8080 tiene `ufw reject` y el 8081 no tiene regla:

```text
$ sudo nmap -sS --reason -p 22,80,8080,8081 debian
PORT     STATE    SERVICE         REASON
22/tcp   open     ssh             syn-ack ttl 64
80/tcp   open     http            syn-ack ttl 64
8080/tcp closed   http-proxy      reset ttl 64
8081/tcp filtered blackice-icecap no-response
```

- `reset`: el equipo contestó que no. Se ve igual que un puerto sin servicio.
- `no-response`: nadie contestó. El firewall descartó.

Contra Rocky, con nginx escuchando en el 80 sin abrir:

```text
$ sudo nmap -sS -p 80 --reason rocky
80/tcp filtered http    admin-prohibited ttl 64
```

Hay un servicio y sale `filtered`: el firewall no lo deja ver.

> **Nota docente:** primera salida de `debian-servicio-web-2026-11-26.txt` (paso 6), recortada: faltan las líneas `Starting Nmap`, `Nmap scan report`, `Host is up`, `MAC Address` y `Nmap done`. La segunda es de `rocky-servicio-web-2026-11-26.txt`, también recortada: se dejó la línea del puerto y el encabezado de columnas se omitió. Con `sudo`, `-sS` es el escaneo por omisión; con `-sT` salieron los mismos estados, con `conn-refused` como motivo del `closed`. En Rocky, el 8080 (sin servicio) también sale `filtered` y no `closed`: firewalld rechaza todo lo no permitido con un ICMP, y `nmap` lo toma como filtrado; el rechazo de ufw (`reset`) y el de firewalld (ICMP) son distintos. El 9090, permitido y sin servicio, es el único `closed` en Rocky. Un escaneo largo es en sí una pista de que algo descarta: sin ufw, los mil puertos se escanearon en 0,08 s; con ufw y solo el 22, en 6,55 s (`Not shown: 999 filtered tcp ports (no-response)`). `nmap -sU` y `nmap -6` no se probaron (sin probar). Para el laboratorio, la trampa «Host seems down» (ya no es diapositiva), `debian-servicio-web-2026-11-26.txt` (pasos 2 y 2b), salidas recortadas: faltan las líneas `Starting Nmap`, `Nmap scan report`, `Host is up` y `Nmap done`. Con ufw activo y sin regla para el 80, desde Rocky, `nmap -p 22,80,8080 debian` dio `Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn`; con `nmap -Pn -p 22,80,8080 debian`, el 22 `open ssh`, el 80 `filtered http` y el 8080 `filtered http-proxy`. `nmap` dijo que el equipo no estaba y sí estaba (el 22 aparece abierto). Sin `sudo`, `nmap` decide si un equipo existe intentando conectarse al 80 y al 443; si el firewall los descarta, concluye que no hay nadie. Se resuelve con `-Pn` o con `sudo nmap`. El `ping -c 2 debian` del mismo paso contestó. Con `sudo nmap` el escaneo corrió, porque descubre el equipo por ARP en la misma red; con `ufw allow 80/tcp`, el `nmap` sin privilegios volvió a ver el equipo. La explicación del 80 y el 443 sale de la documentación de nmap: lo que se vio es el comportamiento. La misma nota apareció contra Rocky, sin `sudo` y sin `-Pn` (tardó 0,02 s; `rocky-servicio-web-2026-11-26.txt`). Es lo primero que van a encontrar los alumnos en el laboratorio.

---

<a id="puertos_de_los_servicios_del_curso"></a>

### Puertos de los servicios del curso

Para abrir algo hay que saber qué puerto usa:

| Servicio | Puerto | Dónde lo vimos |
| --- | --- | --- |
| SSH | 22/tcp | clase 18 |
| Web (nginx) | 80/tcp | clase 18 |
| Web de prueba | 8080/tcp | Laboratorio 19.2 |
| DNS (BIND) | 53, TCP y UDP | clase 19 |
| NFS versión 4 | 2049/tcp | clase 21 |
| Samba | 445/tcp | clase 21 |
| Cockpit | 9090/tcp | clase 18 |

Con el número alcanza en las dos herramientas: `sudo ufw allow 80/tcp` y `sudo firewall-cmd --add-port=80/tcp`.

Se abre solo lo que el servidor realmente use. Los [puertos](../clase17.html#/puertos) ya los vimos en la clase 17.

> **Nota docente:** los puertos salen de las clases anteriores. De la tabla se probaron el 22 (`allow ssh` se resolvió a `22/tcp`), el 80 (ufw con `allow 80/tcp`, firewalld con el servicio `http`) y el 8080 (`ufw reject` y `firewall-cmd --add-port=8080/tcp`). La forma `ufw allow N/tcp` y `firewall-cmd --add-port=N/tcp` se probó con 80 y 8080; con 53, 2049 y 445 no se corrió (sin probar). Los nombres de servicio de firewalld (`dns`, `nfs`, `samba`) y el contenido de los perfiles de ufw `DNS`, `NFS` y `CIFS` no se miraron, por eso no figuran en la tabla (sin probar). Samba usa además 139/tcp y UDP 137 y 138 para NetBIOS. NFS v3, que necesita más puertos, es la razón de que la clase 21 use v4. Sin práctica de todos los servicios.

---

<a id="consultas_2"></a>

### Consultas

Repaso de lo que vimos desde la mitad de la clase:

- firewalld: zonas, servicios y puertos, y lo que trae de fábrica la zona `public`
- En ejecución frente a permanente, `--reload` y el 8080 del Laboratorio 19.2
- El orden para no quedarse afuera, y la sesión nueva
- Lo que ufw y firewalld conservan al reiniciar
- Probar un puerto con `nc`, y los estados `open`, `closed` y `filtered` con `nmap --reason`
- Los puertos de los servicios del curso

---

<a id="cierre"></a>

## Cierre

---

<a id="resumen"></a>

### Resumen

- Un firewall de host decide por dirección, puerto y protocolo qué conexiones entran. No arregla un servicio mal configurado.
- Las reglas se leen en orden y, si ninguna coincide, manda la regla por default.
- Descartar deja esperando (`curl` tarda, `nmap` dice `filtered`); rechazar contesta al instante.
- nftables corre por debajo: lo leemos con `nft list`. iptables es la sintaxis vieja que todavía se encuentra.
- ufw en Debian: `default deny incoming`, `allow ssh` antes de `enable`, `status verbose` y `delete`. `limit` frena intentos repetidos.
- firewalld en Rocky: zonas, servicios y puertos. Sin `--permanent`, la regla se pierde con `--reload` o al reiniciar.
- Para no quedarse afuera: SSH primero, una sesión nueva como prueba y la consola de VirtualBox como salida.
- `nmap` mira desde afuera: `open`, `closed` y `filtered` dicen qué contesta, y `--reason` dice por qué.

---

<a id="labs"></a>

## Actividades prácticas y laboratorios

---

<a id="labs_clase"></a>

### Actividad práctica: Laboratorios 21.1 y 21.2

Los dos laboratorios arman la red interna entre las dos VM y prueban el firewall desde la otra:

- Laboratorio 21.1, ufw: nginx en Debian, la regla por default, SSH primero, abrir el 80 y comparar descartar y rechazar con `nc` y `nmap` desde Rocky.
- Laboratorio 21.2, firewalld: nginx en Rocky, abrir `http` en ejecución, ver cómo se pierde con `--reload` y dejarlo permanente, con `nc` desde Debian.

[Laboratorio 21.1: firewall con ufw](https://github.com/kity-linuxero/linux410-labs/blob/main/lab21/lab21.1.md)

[Laboratorio 21.2: firewall con firewalld](https://github.com/kity-linuxero/linux410-labs/blob/main/lab21/lab21.2.md)

> **Nota docente:** los laboratorios están escritos y probados en las VM el 2026-11-26 (`clases/clase22/validacion-laboratorio.md`); los enlaces funcionan cuando se haga el push de `linux410-labs`. Cada uno se puede hacer sin el otro: solo suponen la Debian con SSH del Laboratorio 3 y la OVA de Rocky, y arman la red interna a mano. En Debian hay que correr `sudo apt update` antes de instalar. En Rocky, `firewall-cmd` va siempre con `sudo`. La numeración sigue la de los laboratorios, que va una atrás de la de las clases.

---

<a id="referencias"></a>

### Referencias

- Ayuda local: `man ufw`, `man firewall-cmd`, `man nft`, `man iptables`, `man nc`, `man nmap`.

> **Nota docente:** solo nombres de páginas man; no se comprobó en las VM que estén instaladas ni se verificó ninguna dirección web. Si se quieren enlaces, hay que comprobarlos antes (como se hizo con las referencias de la clase 21).

---

<a id="fin"></a>


