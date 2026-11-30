<a id="inicio"></a>

# Administración de servidores GNU/Linux

## Clase 23: Hardening y VPN con WireGuard

Módulo 3: Seguridad Informática sobre Servidores GNU/Linux. Última clase del curso.

---

<a id="index"></a>

### Temas de la clase 23

- [Hardening: la lista de revisión de un servidor](#hardening)
- [Qué escucha, cuentas, firewall y registros](#que_escucha_y_que_arranca_solo)
- [fail2ban: banear a quien insiste](#fail2ban_que_hace)
- [`lynis`, las guías y las herramientas de auditoría](#lynis_y_las_guias)
- [Qué resuelve una VPN y por qué WireGuard](#vpn)
- [Configurar WireGuard entre las dos VM](#como_funciona_wireguard)
- [Firewall y VPN: el puerto 51820](#firewall_y_vpn_el_51820)
- [Actividades prácticas y laboratorios](#labs_clase)

[Exportar a PDF](../clase23.html?print-pdf)

---

<a id="objetivos_de_la_clase"></a>

### Objetivos de la clase

Al finalizar vas a poder:

- Revisar un servidor con las cinco preguntas de hardening y corregir lo que sobra.
- Comprobar cómo quedó sshd y quién tiene privilegios.
- Explicar qué hace fail2ban, ver un ban y desbanear sin quedarte afuera.
- Armar un túnel WireGuard entre dos equipos y comprobarlo con `wg show`.
- Abrir en el firewall el puerto que necesita la VPN.

---

<a id="lo_que_ya_vimos"></a>

### Lo que ya vimos

- [Clase 8](../clase8.html#/menor_privilegio): usuarios, grupos, `sudo` y el menor privilegio.
- [Clase 9](../clase9.html#/permisos_en_un_archivo): permisos, y la [umask](../clase9.html#/umask_decidir_como_nacen_los_archivos).
- [Clase 10](../clase10.html#/revision_minima_de_un_servidor): la revisión mínima de un servidor.
- [Clase 14](../clase14.html#/journalctl): `journalctl`.
- [Clase 17](../clase17.html#/que_servicios_escuchan): `ss` y qué servicios escuchan.
- [Clase 18](../clase18.html#/hardening_de_sshd): hardening de sshd, y los [túneles SSH](../clase18.html#/tuneles_ssh).
- [Clase 22](../clase22.html#/que_hace_un_firewall): firewall, regla por default, ufw y firewalld.

> **Nota docente:** todas las anclas con `#/` se comprobaron con grep como `id` de `<section>` en `linux410/clase8.html`, `clase9.html`, `clase10.html`, `clase14.html`, `clase17.html`, `clase18.html` y `clase22.html` (el 2026-11-29). La clase 12 se enlaza más adelante. Esta es la última clase de contenido; después viene el TP final del 2026-12-04. Cada tema arranca con la idea y después van los comandos. SUID y las opciones de montaje (`noexec`, `nosuid`, `nodev`) quedan fuera, por acuerdo.

---

<a id="hardening"></a>

## Hardening

---

<a id="que_es_hacer_hardening"></a>

### Qué es hacer hardening

Hardening es achicar lo que un atacante puede aprovechar en un equipo y dejar el resto bajo control. Se apoya en tres ideas que ya usamos:

- Superficie de ataque chica: cada servicio que escucha es una puerta.
- Menor privilegio: cada servicio con su usuario.
- Capas: si una falla, ayuda la que sigue. El firewall de la clase 22 es una. SELinux en Rocky y AppArmor en Debian son otra: limitan qué puede hacer cada programa, más allá de los permisos.

Se revisa cada tanto y después de cada cambio importante. La lista son las cinco preguntas de siempre:

1. ¿Con qué usuario corre el servicio?
2. ¿En qué interfaz y puerto escucha?
3. ¿Qué permisos tienen sus archivos y directorios?
4. ¿Qué registra, y dónde?
5. ¿Quién puede llegar hasta él?

> **Nota docente:** las cinco preguntas se aplicaron a sshd en la clase 18 y a BIND en la clase 19, y son las del TP final. En la clase 22 la quinta se respondió con el firewall; hoy se recorre la lista sobre el sistema entero. Una lista de hardening nunca es completa: las guías largas tienen cientos de ítems y no todos aplican. Se pide el criterio y los comandos que lo sostienen. Errores frecuentes: pensar que hardening es instalar un producto, y endurecer sin poder volver atrás (antes de tocar sshd o el firewall, una segunda sesión abierta o la consola de VirtualBox; la [clase 12](../clase12.html#/probar_antes_de_reiniciar) tiene la misma idea para `fstab`). SELinux y AppArmor solo se nombran: Rocky trae SELinux en modo `Enforcing` (`getenforce`) y no se apaga cuando algo falla; en la Debian de servidor AppArmor está activo pero no confina ningún proceso, ni siquiera sshd, así que no hay que prometerlo. El detalle y las demostraciones probadas están en el apunte, tema 9. Del apunte, tema 1.

---

<a id="que_escucha_y_que_arranca_solo"></a>

### Qué escucha y qué arranca solo

Dos listas distintas. Lo que escucha ahora es la superficie visible. Lo que arranca solo es lo que va a escuchar mañana.

```text
$ sudo ss -tulpn
Netid State  Local Address:Port  Process
udp   UNCONN 10.0.2.15:68        users:(("dhcpcd",pid=863,fd=3))
tcp   LISTEN 0.0.0.0:22          users:(("sshd",pid=748,fd=6))
tcp   LISTEN [::]:22             users:(("sshd",pid=748,fd=7))
$ systemctl list-unit-files --type=service --state=enabled
```

La Debian de fábrica tiene 16 servicios habilitados. Los que no usamos se apagan, como en la [clase 17](../clase17.html#/que_servicios_escuchan).

> **Nota docente:** `ss` de `debian-hardening-2026-11-29.txt`, recortado: se sacaron las columnas `Recv-Q`, `Send-Q` y `Peer Address`, y las líneas UDP 546 de IPv6. La lista de habilitados da 16 unidades en Debian y 24 en Rocky (`rocky-hardening-2026-11-29.txt`); no se proyecta entera. En Rocky, `ss` muestra `sshd` en el 22 y `chronyd` solo en `127.0.0.1` y `[::1]`. Un servicio habilitado no siempre está activo: `bluetooth.service` está `enabled` e `inactive` en las dos VM, porque la unidad exige `/sys/class/bluetooth`. Sirve para explicar `is-enabled` frente a `is-active`. Errores frecuentes: mirar solo `ss` y olvidarse de lo habilitado, apagar sin saber qué hace (antes `systemctl status` y `man`) y creer que `disable` baja el servicio (sin `--now` sigue hasta el próximo reinicio).

---

<a id="apagar_lo_que_no_se_usa"></a>

### Apagar lo que no se usa

En la Debian de la VM corre `wpa_supplicant`, el servicio del wifi, y la VM no tiene placa wifi:

```text
$ sudo systemctl disable --now wpa_supplicant
```

`disable` quita el arranque, `--now` además lo baja. Los servicios en ejecución pasaron de 10 a 9 y la red siguió andando. Para deshacerlo: `sudo systemctl enable --now wpa_supplicant`.

En una notebook con wifi, esto cortaría la conexión. Apagar depende de lo que hace la máquina.

> **Nota docente:** de `debian-servicio-apagar-2026-11-29.txt`: tras el `disable --now`, `is-enabled` dice `disabled`, `is-active` dice `inactive`, `ps -C wpa_supplicant` no muestra procesos y `ping` a `10.0.2.2` contesta. No se muestran esas salidas en la diapositiva. Alternativa para el laboratorio: instalar `avahi-daemon`, que escucha UDP 5353, y apagarlo con `sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket`; imprime un aviso (`Disabling 'avahi-daemon.service', but its triggering units are still active`), termina con código 1 y el servicio queda apagado igual. Si se pasa solo el `.service`, el socket lo vuelve a levantar (aviso sin probar por separado). `mask` impide que otro servicio lo arranque (de la documentación de `systemctl(1)`, sin probar).

---

<a id="un_modulo_que_no_se_usa_copy_fail"></a>

### Un módulo que no se usa: Copy Fail

En abril de 2026 se publicó Copy Fail (CVE-2026-31431). Un usuario común podía hacerse root aprovechando `algif_aead`, un módulo del kernel que en un servidor casi no se usa. Hasta que salió el kernel corregido, la mitigación fue no dejar que se cargue:

```text
$ echo "install algif_aead /bin/false" \
  | sudo tee /etc/modprobe.d/copyfail.conf
$ sudo modprobe algif_aead
modprobe: ERROR: Error running install command '/bin/false' for module algif_aead: retcode 1
```

Es la misma idea que con los servicios, aplicada a un módulo del kernel. El arreglo definitivo fue actualizar el kernel, y el de nuestras VM ya lo trae. Más detalle en [copy.fail](https://copy.fail/).

> **Nota docente:** pedido del docente el 2026-11-29. Salidas de `validacion/copyfail-2026-11-29.txt`, en Debian 13: `algif_aead` es un módulo (`CONFIG_CRYPTO_USER_API_AEAD=m`) y no está cargado; con el archivo puesto, `modprobe -n -v algif_aead` muestra `install /bin/false` y `modprobe` falla con código 1 (la salida sigue con `could not insert 'algif_aead': Invalid argument`). El archivo se borró enseguida. Si el módulo ya estaba cargado, se descarga con `sudo rmmod algif_aead` o se reinicia. En Rocky 9 el código viene compilado dentro del kernel (`filename: (builtin)`), así que `modprobe.d` no sirve: la mitigación publicada para RHEL era el parámetro de arranque `initcall_blacklist=algif_aead_init` (guía de UW-Madison, sin probar). Los dos kernels de las instantáneas traen el arreglo en su changelog: Debian 6.12.113 («Revert to operating out-of-place (CVE-2026-31431)») y Rocky 5.14.0-687. Qué es: el módulo da acceso desde programas comunes a funciones de cifrado del kernel (interfaz `AF_ALG`); el ataque escribía 4 bytes en la caché de un archivo legible, por ejemplo un binario con setuid, sin tocar el disco. Afecta a kernels desde el 4.17 y se publicó el 2026-04-29 (CERT/CC VU#260001, [https://kb.cert.org/vuls/id/260001](https://kb.cert.org/vuls/id/260001)). CERT advierte que bloquearlo puede afectar a programas que usen `AF_ALG`; que casi no se use en un servidor es criterio del docente, y las fuentes no dan ejemplos de quién lo usa.

---

<a id="ssh_comprobar_como_quedo"></a>

### SSH: comprobar cómo quedó

La receta ya la hicimos en la [clase 18](../clase18.html#/hardening_de_sshd). Acá solo se comprueba. `sshd -T` muestra la configuración que está en uso, no lo que dice el archivo:

```text
$ sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|port '
port 22
permitrootlogin without-password
passwordauthentication yes
```

Es la configuración de fábrica. `without-password` es el nombre viejo de `prohibit-password`: root no entra con contraseña.

Con el hardening de la clase 18 tendría que decir `permitrootlogin no` y `passwordauthentication no`.

> **Nota docente:** salida de `debian-hardening-2026-11-29.txt` (la de Rocky es igual, `rocky-hardening-2026-11-29.txt`). En Debian, `sshd_config` no define esas dos opciones y `sshd_config.d/` está vacía: el valor sale de los defaults compilados. Con `/etc/ssh/sshd_config.d/10-hardening.conf` (`PermitRootLogin no` y `PasswordAuthentication no`) `sshd -t` dio `sshd-t-ok` y `sshd -T` mostró los dos en `no`; se borró el archivo y volvió lo anterior. No se recargó el servicio ni se probó una conexión. Cuidado: apagar `PasswordAuthentication` deja afuera a quien todavía no copió su clave; el orden es el de la clase 18 (clave probada en otra sesión, `sshd -t`, recargar). Errores frecuentes: mirar el archivo y no `sshd -T` (un `Include` o una opción duplicada cambian el resultado), recargar sin `sshd -t` y creer que cambiar el puerto protege (solo baja el ruido de los escaneos; criterio general, sin probar).

---

<a id="cuentas_y_privilegios"></a>

### Cuentas y privilegios

Cada cuenta es una puerta más. Se mira quién tiene shell, quién puede ser administrador y qué quedó de usos anteriores:

```text
$ getent passwd | awk -F: '$7 !~ /(nologin|false|sync)$/'
root:x:0:0:root:/root:/bin/bash
cristian:x:1000:1000:cristian,,,:/home/cristian:/bin/bash
$ getent group sudo
sudo:x:27:cristian
$ sudo passwd -S root
root L 2026-08-27 0 99999 7 -1
```

`L` es contraseña bloqueada. En Rocky el grupo es `wheel`. `chage -l` muestra si la contraseña caduca (la [clase 8](../clase8.html#/repaso_root_y_sudo) lo explica).

> **Nota docente:** de `debian-hardening-2026-11-29.txt`, recortada: en la VM de pruebas había otras dos cuentas con shell, `ana` y `bruno`, restos del Laboratorio 7; en la VM de cada alumno la lista depende de lo que haya hecho. El filtro saca también `sync`, una cuenta histórica cuya «shell» es `/bin/sync`: no abre sesión, solo vacía los búferes al disco. Sin `|sync` en el filtro aparece en la lista. En Rocky, `getent group wheel` dio `wheel:x:10:usuario`, `passwd -S root` dio `LK` (bloqueada) y `usuario` dio `PS`. `chage -l cristian`: la contraseña nunca caduca; `lynis` lo sugiere revisar (`AUTH-9286`). En la VM de pruebas hay un `/etc/sudoers.d/90-pruebas` con `NOPASSWD: ALL` que los alumnos no tienen: no mostrar en pantalla sin aclararlo. Bloquear una cuenta: `sudo passwd -l cuenta` (de la documentación, `passwd(1)`, sin probar). `passwd -l` no necesariamente impide entrar por SSH con clave (sin probar): para cerrar del todo hay que cambiar la shell o sacar la clave de `authorized_keys`. Error frecuente: confundir una cuenta de servicio con una de persona.

---

<a id="firewall_y_registros"></a>

### Firewall y registros

Firewall: regla por default restrictiva y solo lo necesario abierto. Está en la [clase 22](../clase22.html#/que_hace_un_firewall); acá solo se comprueba con `sudo ufw status verbose` en Debian y `sudo firewall-cmd --list-all` en Rocky.

Registros: un ataque deja rastros. En Debian 13 el registro de SSH está en el journal ([clase 14](../clase14.html#/journalctl)):

```text
$ sudo journalctl -u ssh
...
sshd-session[83636]: Failed password for cristian from
192.168.50.20 port 55530 ssh2
...
```

La pregunta es qué intentos fallidos hubo y de dónde vinieron.

> **Nota docente:** línea de `fail2ban-2026-11-29.txt` (`journalctl -u ssh`), recortada: sin la fecha ni el nombre del equipo, y partida en dos renglones para la diapositiva. El servicio se llama `ssh` en Debian y `sshd` en Rocky. Debian 13 no tiene `/var/log/auth.log` y `rsyslog` está inactivo. Rocky tiene `rsyslog` y `auditd` activos, con `/var/log/audit/audit.log`. Lo que bloquea ufw queda como `[UFW BLOCK]` en `journalctl -k`. En la Debian de partida no hay ufw ni reglas (`nft list ruleset` imprime 0 líneas); `lynis` lo marca como advertencia `FIRE-4512`. En Rocky, `firewalld` está activo con la zona `public`. Errores frecuentes: buscar `/var/log/auth.log` en Debian 13 y filtrar por `-u sshd` en Debian.

---

<a id="fail2ban_que_hace"></a>

### fail2ban: qué hace

Una contraseña débil se prueba muchas veces. fail2ban lee el registro, cuenta los fallos por dirección y, pasado un límite, banea esa dirección en el firewall por un tiempo. Tres piezas:

- Jaula (*jail*): qué servicio se vigila y con qué límites. La de SSH se llama `sshd`.
- Filtro: la expresión que reconoce un fallo en el registro.
- Acción: qué se hace con la dirección. En Debian 13 escribe en nftables:

```text
tcp dport 22 ip saddr @addr-set-sshd
    reject with icmp port-unreachable
```

```text
$ sudo apt install fail2ban
```

Con instalarlo ya anda: la jaula `sshd` viene activa. No reemplaza a las claves de la clase 18; frena a quien insiste.

> **Nota docente:** de `fail2ban-2026-11-29.txt`. Versión `1.1.0-8`, 16 paquetes, 1.861 kB de descarga. La jaula `sshd` viene activa por `/etc/fail2ban/jail.d/defaults-debian.conf`: `backend = systemd` (Debian 13 no tiene `auth.log`) y `banaction = nftables`. La regla de la diapositiva es del `nft list ruleset` con un ban: una tabla propia `inet f2b-table`, prioridad `-1`, recortada a una línea de la cadena `f2b-chain`. Convive con ufw y también anda sin ufw. El rechazo es con `reject`, como en la clase 22: desde afuera se ve `Connection refused`, no un timeout. fail2ban se había nombrado junto a `ufw limit` en la clase 22. Rocky: no está en los repositorios base; con `epel-release` aparece `fail2ban` 1.1.0-6.el9 con `fail2ban-firewalld`. No se instaló ni se probó en Rocky (sin probar). Errores frecuentes: creer que protege una contraseña como `1234` (frena la fuerza bruta lenta), y mirar `fail2ban-client status` en lugar de `status sshd`.

---

<a id="fail2ban_jail_local"></a>

### fail2ban: jail.local

Los valores de fábrica no se tocan: se escriben en `jail.local`.

```text
$ cat /etc/fail2ban/jail.local
[sshd]
enabled = true
maxretry = 3
findtime = 10m
bantime = 5m
ignoreip = 127.0.0.1/8 ::1
$ sudo fail2ban-client -t
OK: configuration test is successful
$ sudo systemctl restart fail2ban
```

- `maxretry`: fallos permitidos.
- `findtime`: la ventana en la que se cuentan.
- `bantime`: cuánto dura el ban.
- `ignoreip`: direcciones que nunca se banean.

Nunca pruebes desde la laptop: con la NAT de VirtualBox todo llega desde `10.0.2.2` y te banearías la única entrada. Ver el ban y desbanear queda para el laboratorio.

> **Nota docente:** de `fail2ban-2026-11-29.txt`. De fábrica, `jail.conf` trae `maxretry = 5`, `findtime = 10m` y `bantime = 10m`; con este `jail.local`, `fail2ban-client get sshd maxretry`, `bantime` y `findtime` devolvieron `3`, `300` y `600` (segundos). `jail.conf` no se edita porque un paquete puede pisarlo. La acción en uso se ve con `fail2ban-client get sshd actions` (`nftables`); `get sshd banaction` no existe. En la VM de pruebas el archivo se creó con `tee`; en la diapositiva se muestra con `cat`. La diapositiva «fail2ban: ver el ban y desbanear» salió el 2026-11-30 y quedó para el Laboratorio 22.3. Lo que decía su nota: de `fail2ban-2026-11-29.txt`, con los espacios de las tabulaciones reducidos. Una sola orden `ssh cristian@192.168.50.10` con la contraseña equivocada tres veces ya banea: `NumberOfPasswordPrompts` es 3 y `maxretry` es 3. El ban aparece uno o dos segundos después del tercer fallo; en `/var/log/fail2ban.log`, `NOTICE [sshd] Ban 192.168.50.20`. Desde Rocky: `Connection refused` al instante en el 22, y `ping` sigue contestando (el ban es solo del puerto 22). `unbanip` imprimió `1`; `Currently banned` volvió a 0 y `Total banned` queda. Con `bantime` de 1 minuto, el `Unban` llegó a los 60 segundos. Con `fail2ban-client set sshd addignoreip 192.168.50.0/24`, cinco fallos desde Rocky no banearon (`Ignore 192.168.50.20 by ip`): sirve para la red de administración y, en el laboratorio, hay que sacarla para ver el ban (`delignoreip`). Baneo de `10.0.2.2` y recuperación por la consola de VirtualBox: no se probó, se evitó a propósito (sin probar). Para atacar desde Rocky sin escribir tres veces la contraseña, `sshpass` (en AppStream, 27 kB). Error frecuente: editar `jail.conf` en lugar de `jail.local`, y poner `bantime` o `findtime` tan chicos que el ban no llega a aplicarse.

---

<a id="lynis_y_las_guias"></a>

### lynis y las guías

`lynis` es una auditoría automática: recorre el sistema y deja un índice y una lista de sugerencias. No arregla nada.

```text
$ sudo lynis audit system --quick
  Hardening index : 63 [############        ]
  Tests performed : 256
  Warnings (4):
  Suggestions (48):
  * Consider hardening SSH configuration [SSH-7408]
  * Consider using a tool to automatically apply upgrades [PKGS-7420]
  * Install fail2ban to automatically ban hosts ... [DEB-0880]
```

El 63 sirve para comparar una corrida con otra del mismo equipo. No es un porcentaje de seguridad. Las guías dicen qué comprobar: los CIS Benchmarks, que tienen una para Debian y otra para Rocky, y la guía «Security hardening» de RHEL 9.

> **Nota docente:** de `debian-lynis-2026-11-29.txt` y `debian-lynis-completo-2026-11-29.txt`, recortada: las líneas se reordenaron (en la salida real, los totales están en el cierre y las sugerencias, antes), y la tercera sugerencia lleva `...` en lugar de `that commit multiple authentication errors`. `lynis` 3.1.4-1 en el repositorio de Debian, `sudo apt install -y lynis`; se corre con `sudo`. Con `--quick` no pide Enter. Corrido sobre la Debian tal cual viene, con 44 paquetes sin actualizar, sin ufw ni `unattended-upgrades`. Son 807 líneas. Las cuatro advertencias: `PKGS-7392`, `NETW-2704`, `NETW-2705` y `FIRE-4512`. Las sugerencias se relacionan con lo visto hoy: SSH (`SSH-7408`, nueve veces), actualizaciones (`PKGS-7392`, `PKGS-7420`), fail2ban (`DEB-0880`) y cuentas (`AUTH-9286`, `AUTH-9282`). Mezcla español (secciones y estados como `ENCONTRADO`) con inglés (sugerencias). Guías: CIS Benchmarks ([https://www.cisecurity.org/cis-benchmarks](https://www.cisecurity.org/cis-benchmarks)) y «Security hardening» de RHEL 9 ([https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/index](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/index)), las dos abiertas en el navegador el 2026-11-29. El «Securing Debian Manual» ya no está en debian.org (la dirección da 404), por eso salió. Error frecuente: correr `lynis` para llegar a 100 o aplicar sugerencias sin entender qué hacen. En Rocky no se corrió.

---

<a id="herramientas_de_auditoria"></a>

### Mirar como un atacante

`lynis` revisa desde adentro. Para ver lo que ve un atacante se usan herramientas que prueban el equipo desde la red:

- [Kali Linux](https://gitlab.com/kalilinux): una distribución basada en Debian, armada para pruebas de penetración. Trae `nmap` y Metasploit instalados.
- [OpenVAS](https://github.com/greenbone/openvas-scanner) (Greenbone): escanea un equipo por la red y lista las vulnerabilidades conocidas de lo que encuentra. En Kali se instala con `sudo apt install gvm`.
- [Metasploit](https://github.com/rapid7/metasploit-framework): una colección de exploits conocidos. Sirve para comprobar si una vulnerabilidad se puede aprovechar de verdad.

Se usan solo contra equipos propios o con autorización por escrito.

Fuentes: [kali.org/tools](https://www.kali.org/tools/), [gitlab.com/kalilinux](https://gitlab.com/kalilinux), [github.com/greenbone/openvas-scanner](https://github.com/greenbone/openvas-scanner) y [github.com/rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework).

> **Nota docente:** pedido del docente el 2026-11-30; sin práctica ni prueba en las VM. Datos de las páginas de herramientas de Kali ([kali.org/tools](https://www.kali.org/tools/)), revisadas el 2026-11-30: `metasploit-framework` y `nmap` están en el metapaquete `default`; `gvm` (Greenbone Vulnerability Management, el nombre actual de OpenVAS; la página dice que antes se llamaba así) está en los metapaquetes `everything` y `vulnerability`, no en la instalación por default, y se prepara con `sudo gvm-setup` después del `apt install`. `nmap` ya lo vieron en la clase 22. Lo de la autorización: entrar o probar un sistema ajeno sin permiso es delito en Argentina (Ley 26.388 de delitos informáticos, que incorporó el acceso indebido al Código Penal). Repositorios: Kali se desarrolla en GitLab (`gitlab.com/kalilinux`; la organización de GitHub no tiene repositorios públicos), OpenVAS en `github.com/greenbone/openvas-scanner` y Metasploit en `github.com/rapid7/metasploit-framework`. Si preguntan por la diferencia: OpenVAS compara versiones y respuestas contra una base de vulnerabilidades y no ataca; Metasploit ejecuta el ataque.

---

<a id="snort_un_ids"></a>

### Snort: detectar ataques en la red

[Snort](https://github.com/snort3/snort3) es un IPS (*Intrusion Prevention System*) de código abierto. Usa reglas que describen actividad maliciosa en la red, busca los paquetes que coinciden y genera alertas. Puesto en línea con el tráfico, también los frena. Además sirve para capturar paquetes, como `tcpdump`, y para registrarlos.

```text
alert icmp any any -> $HOME_NET any (msg:"Ping"; sid:1000001;)
```

- El firewall decide por dirección y puerto.
- fail2ban lee los registros de un servicio y banea.
- Snort mira el contenido de los paquetes.
- [CrowdSec](https://github.com/crowdsecurity/crowdsec) lee los registros como fail2ban y comparte con otros servidores las direcciones que atacan.

Fuentes: [snort.org](https://www.snort.org/) («What is Snort?»), [github.com/snort3/snort3](https://github.com/snort3/snort3) y [github.com/crowdsecurity/crowdsec](https://github.com/crowdsecurity/crowdsec).

> **Nota docente:** pedido del docente el 2026-11-30; conceptual, sin práctica ni prueba en las VM. La regla avisa cada vez que llega un ping a la red propia: acción (`alert`), protocolo, origen, flecha, destino y, entre paréntesis, el mensaje y el identificador (los `sid` propios empiezan en 1000000). Es el ejemplo clásico de la documentación de Snort, recortado. No se probó en esta preparación. La descripción resume el apartado «What is Snort?» de [snort.org](https://www.snort.org/) (leído el 2026-11-30): el IPS de código abierto más usado, con reglas que definen actividad maliciosa y generan alertas; puede ir *inline* para frenar los paquetes; tres usos: capturador de paquetes como tcpdump, registrador de paquetes y sistema completo de prevención de intrusos. Las reglas vienen en dos conjuntos: el «Community Ruleset», libre, y el «Subscriber Ruleset» de Cisco Talos. Hoy es de Cisco y la versión actual es Snort 3. Debian 13 no trae Snort en sus repositorios (packages.debian.org da error para `snort` en trixie); trae Suricata (`suricata` 7.0.10), otro IDS/IPS con reglas de formato parecido. En Kali está en los repositorios (`sudo apt install snort`), fuera de la instalación por default. Genera muchas alertas: el trabajo está en ajustar las reglas para que avise lo que importa. CrowdSec (agregado a pedido del docente el 2026-11-30): su repositorio se describe como IDS/IPS, WAF y detección de bots de código abierto, con una lista de bloqueo de IP armada entre todos; como fail2ban, analiza registros, y el bloqueo lo hace un componente aparte (los *bouncers*). No se probó. Repositorios: Snort 3 en `github.com/snort3/snort3` y CrowdSec en `github.com/crowdsecurity/crowdsec`.

---

<a id="honeypot"></a>

### Honeypot: una trampa a la vista

Un honeypot es un servicio falso que parece real. Nadie legítimo tendría que conectarse, así que todo lo que llega es un escaneo o un ataque, y queda registrado qué intentó hacer.

[Cowrie](https://github.com/cowrie/cowrie) simula un servidor SSH. El atacante «entra» a una shell falsa y Cowrie anota los usuarios, las contraseñas y los comandos que probó. Se levanta con Docker:

```text
$ docker run -p 2222:2222 cowrie/cowrie:latest
$ ssh -p 2222 root@localhost
```

Más completos: [OpenCanary](https://github.com/thinkst/opencanary) y [T-Pot](https://github.com/telekom-security/tpotce).

Fuentes: [github.com/cowrie/cowrie](https://github.com/cowrie/cowrie) (README), [github.com/thinkst/opencanary](https://github.com/thinkst/opencanary) y [github.com/telekom-security/tpotce](https://github.com/telekom-security/tpotce).

> **Nota docente:** pedido del docente el 2026-11-30; sin práctica ni prueba en las VM. Los dos comandos son los del README de Cowrie (`github.com/cowrie/cowrie`, revisado el 2026-11-30), que propone Docker o `pip` como las formas más fáciles de un primer honeypot. Docker lo vieron en la clase 20. El 2222 es dentro de la VM y no choca con el reenvío de VirtualBox, que lleva el 2222 de la anfitriona al 22 de la Debian; para probarlo desde la anfitriona habría que agregar otro reenvío. Cowrie también simula Telnet. OpenCanary (Thinkst) imita varios servicios y avisa cuando alguien los toca; T-Pot (Deutsche Telekom) junta muchos honeypots con paneles, y es pesado. Cuidados si preguntan: un honeypot es un servicio más expuesto, así que va aislado y nunca en el mismo equipo que algo que importa; y no reemplaza a nada de lo anterior, sirve para enterarse de qué se intenta. Se relaciona con CrowdSec: las direcciones que caen en un honeypot son buenas candidatas a una lista de bloqueo.

---

<a id="consultas"></a>

### Consultas

Repaso del bloque de hardening:

- Las cinco preguntas como lista de revisión
- `ss -tulpn`, servicios habilitados y `disable --now`
- `sshd -T` frente al archivo de configuración
- Cuentas con shell, `sudo` o `wheel`
- Firewall y registros
- fail2ban: jaula, filtro, acción y `jail.local`
- `lynis` y las guías
- Kali, OpenVAS, Metasploit, Snort y los honeypots

---

<a id="vpn"></a>

## VPN con WireGuard

---

<a id="que_resuelve_una_vpn"></a>

### Qué resuelve una VPN

Una VPN (red privada virtual) hace que dos equipos separados por una red que no controlamos se comporten como si estuvieran en la misma red privada. El tráfico va cifrado y cada extremo tiene una dirección de esa red.

Usos:

- Acceso remoto: una persona entra desde su casa a la red de la oficina.
- Sitio a sitio: se unen dos redes, por ejemplo dos oficinas.
- Enmascarar la IP: el tráfico sale a Internet por el servidor de la VPN, y los sitios ven la dirección de ese servidor en lugar de la nuestra. Así uno aparece conectado desde otro lugar, incluso desde otro país. Es lo que venden las VPN comerciales.

Con las dos VM: la Debian tiene nginx y no queremos publicarlo en la red interna. Con la VPN, solo quien tiene una clave autorizada llega a `10.8.0.1:80`.

> **Nota docente:** conceptual, sin comandos; del apunte, tema 11. El ejemplo es el del Laboratorio 22.2. El tercer uso lo pidió el docente el 2026-11-29. Para que el servidor de la VPN saque todo el tráfico a Internet, el cliente usa `AllowedIPs = 0.0.0.0/0` y el servidor necesita reenvío de IP (`net.ipv4.ip_forward`) y NAT. En el curso no se arma. Si preguntan, el sitio de destino ve la IP del servidor de la VPN, pero el proveedor de la VPN ve todo el tráfico que pasa por él. La red `10.8.0.0/24` es una elección del curso: sirve cualquier rango privado que no choque con las redes de los extremos.

---

<a id="tunel_ssh_y_vpn"></a>

### Túnel SSH y VPN

El túnel `ssh -L` de la [clase 18](../clase18.html#/tuneles_ssh) lleva un puerto TCP de un lado al otro. Un puerto por túnel, y cada programa tiene que apuntar a `localhost:puerto`.

Una VPN agrega una interfaz de red (`wg0`) con su dirección. Cualquier programa que mande tráfico a esa red lo hace por la interfaz, sin saber que hay un túnel, y sirve para TCP, UDP e ICMP.

- El túnel SSH conecta un puerto con un puerto.
- La VPN conecta una red con otra.

> **Nota docente:** del apunte, tema 12. Se vio con `ping` y `curl` sin configurar nada en esos programas (`wireguard-tunel-2026-11-29.txt`). La VPN estaba en la clase 18 y salió del curso el 2026-11-03; el docente la volvió a incluir el 2026-11-29.

---

<a id="ipsec_openvpn_y_wireguard"></a>

### IPsec, OpenVPN y WireGuard

|  | IPsec | OpenVPN | WireGuard |
| --- | --- | --- | --- |
| Dónde corre | kernel | espacio de usuario | kernel |
| Transporte | ESP y UDP 500/4500 | UDP o TCP | UDP |
| Configuración | extensa | media | chica |
| Autenticación | certificados o secretos | certificados | par de claves |

Usamos WireGuard porque:

- está en el kernel de Debian y de Rocky;
- la configuración es un archivo corto por equipo;
- las claves son un par por equipo, parecido a SSH.

> **Nota docente:** la tabla es de la documentación y es una simplificación; no se probó IPsec ni OpenVPN (fuentes: [https://docs.strongswan.org](https://docs.strongswan.org), [https://openvpn.net/community-resources/](https://openvpn.net/community-resources/) y [https://www.wireguard.com](https://www.wireguard.com)). Lo comprobado de WireGuard (`wireguard-paquetes-2026-11-29.txt`): `modinfo wireguard` muestra `wireguard.ko.xz` en Debian 13 (kernel 6.12) y en Rocky 9.8 (kernel 5.14, versión 1.0.0). El módulo no está cargado hasta que se crea la interfaz: `lsmod | grep wireguard` dio vacío antes y listó el módulo después de `wg-quick up`. `modinfo` sin `sudo` da «orden no encontrada» (vive en `/usr/sbin`). Todo se instala con `wireguard-tools`, que trae `wg` y `wg-quick`.

---

<a id="como_funciona_wireguard"></a>

### Cómo funciona WireGuard

```text
Debian (servidor)                           Rocky (cliente)
enp0s8 192.168.50.10     <-- UDP 51820 -->  enp0s8 192.168.50.20
wg0    10.8.0.1/24                          wg0    10.8.0.2/24
clave privada + pública                     clave privada + pública
```

- `wg0`: una placa de red virtual con su dirección. Lo que va a `10.8.0.0/24` pasa por ella.
- Cada equipo tiene una clave privada, que no sale de ahí, y una pública, que se copia al otro.
- Los dos extremos son *peers*: cada uno lista al otro por su clave pública. El que espera hace de servidor (la Debian) y el que inicia, de cliente (la Rocky).

> **Nota docente:** imagen posible, sin hacer: un dibujo con las dos VM, la red interna `192.168.50.0/24` por debajo y `wg0` por encima, con una flecha de la Rocky a la Debian marcada «UDP 51820, cifrado», y las claves a cada lado (privada adentro, pública copiada al otro). El diagrama de texto es del apunte, tema 14. En el protocolo no hay servidor ni cliente: en el laboratorio la Debian espera y la Rocky inicia. Detalle: la interfaz se crea con `ip link add wg0 type wireguard`. Error frecuente: mezclar la clave privada con la pública del otro equipo; se comprueba con `wg show`, que en `peer:` tiene que mostrar la clave pública del otro.

---

<a id="peers_allowedips_y_endpoint"></a>

### Peers, AllowedIPs y Endpoint

En cada peer hay tres datos que conviene entender:

- `AllowedIPs`: qué direcciones se mandan por el túnel hacia ese peer y de qué direcciones se acepta tráfico que venga de él. En la Rocky: `10.8.0.0/24`. En la Debian: `10.8.0.2/32`, solo la de la Rocky.
- `Endpoint`: dónde está el otro extremo, `192.168.50.10:51820`. Hace falta de un solo lado; el que recibe lo aprende del primer paquete.
- `ListenPort`: el puerto UDP donde espera, por convención 51820.

Un paquete de una clave desconocida o de una dirección fuera de `AllowedIPs` se descarta sin responder.

> **Nota docente:** del apunte, tema 14. A `AllowedIPs` la documentación lo llama «cryptokey routing» ([https://www.wireguard.com/#cryptokey-routing](https://www.wireguard.com/#cryptokey-routing)). Si no hay `ListenPort`, el puerto se elige al azar: la Rocky mostró `60565` y en otra corrida `56773`. `ss -ulpn` en la Debian muestra el 51820 en `0.0.0.0` y `[::]` sin nombre de proceso, porque lo mantiene el kernel. Que un escaneo UDP con `nmap -sU` no vea respuesta es de la documentación (sin probar). Que WireGuard no manda nada si no hay tráfico es el comportamiento visto: `latest handshake` envejece (se vieron de 2 a 54 segundos) y se renueva con tráfico; el valor del rekey (2 minutos) es del whitepaper, sin probar.

---

<a id="instalar_y_generar_las_claves"></a>

### Instalar y generar las claves

En las dos VM:

```text
$ sudo apt install wireguard-tools     (Debian)
$ sudo dnf install wireguard-tools     (Rocky)
```

Las claves, con `umask 077` para que la privada nazca legible solo por root (clase 9):

```text
$ sudo sh -c 'umask 077; wg genkey | tee /etc/wireguard/privada.key | wg pubkey > /etc/wireguard/publica.key'
$ sudo cat /etc/wireguard/publica.key
```

La pública se copia al otro equipo. La privada no se muestra ni se copia.

> **Nota docente:** de `wireguard-paquetes-2026-11-29.txt` y `wireguard-tunel-2026-11-29.txt`. Debian: `wireguard-tools` 1.0.20210914-3, un paquete de 84,9 kB. Rocky: `1.0.20210914-4.el9` en AppStream, 113 k; en la instantánea de 9.8, `dnf` pidió además `systemd-resolved` y actualizó cinco paquetes de `systemd` a la 9.9 (7,3 MB en total, `systemd-resolved` queda sin habilitar): el alumno puede tardar más y ver paquetes que no esperaba. Resultado: `privada.key` y `publica.key` de 45 bytes, modo `-rw-------`, dueño root; `/etc/wireguard` es `drwx------`. Sin la `umask`, `tee` crearía la privada legible por todos. Una clave privada impresa o en pantalla compartida se considera comprometida (criterio de seguridad). Las claves de las pruebas eran descartables. Con `wg-quick` y permisos laxos aparece un aviso `world accessible` (de la documentación de `wg-quick(8)`, sin probar).

---

<a id="los_dos_wg0_conf"></a>

### Los dos wg0.conf

`/etc/wireguard/wg0.conf` en cada VM, con modo 600:

```text
# Debian: servidor, espera
[Interface]
PrivateKey = <privada de Debian>
Address = 10.8.0.1/24
ListenPort = 51820

[Peer]
PublicKey = <pública de Rocky>
AllowedIPs = 10.8.0.2/32
```

```text
# Rocky: cliente, inicia
[Interface]
PrivateKey = <privada de Rocky>
Address = 10.8.0.2/24

[Peer]
PublicKey = <pública de Debian>
Endpoint = 192.168.50.10:51820
AllowedIPs = 10.8.0.0/24
```

La Debian hace de servidor: tiene `ListenPort` y espera. La Rocky hace de cliente: tiene el `Endpoint`, la dirección del servidor.

> **Nota docente:** las dos diapositivas de `wg0.conf` se unieron en una el 2026-11-30, para hacer lugar a las de herramientas y Snort. Debian: del apunte, tema 15; el archivo se escribió con `umask 077`, tomando la clave con `$(cat privada.key)`, y quedó en modo 600. Sin línea `DNS`. Pegar la clave pública de un equipo en el otro es lo más fácil de equivocar. Error frecuente: un `AllowedIPs` equivocado deja el túnel arriba y con `handshake`, pero sin tráfico. Rocky: del apunte, tema 15. Como cliente, la Rocky no necesita abrir nada en firewalld con la zona `public` de fábrica: el paquete UDP sale hacia el 51820 de la Debian y las respuestas vuelven como tráfico establecido (`wireguard-tunel-2026-11-29.txt`).

---

<a id="levantar_el_tunel"></a>

### Levantar el túnel

En las dos VM:

```text
$ sudo wg-quick up wg0
[#] ip link add wg0 type wireguard
[#] wg setconf wg0 /dev/fd/63
[#] ip -4 address add 10.8.0.1/24 dev wg0
[#] ip link set mtu 1420 up dev wg0
```

Desde la Rocky, un `ping` y `wg show`:

```text
$ ping -c 3 10.8.0.1
$ sudo wg show
peer: s1asx3pX...Pi4=
  endpoint: 192.168.50.10:51820
  allowed ips: 10.8.0.0/24
  latest handshake: 2 seconds ago
  transfer: 476 B received, 532 B sent
```

> **Nota docente:** salidas de `wireguard-tunel-2026-11-29.txt`. `wg-quick up` es la de Debian (10.8.0.1); la de Rocky es igual con `10.8.0.2/24`. `wg show` es el de Rocky, recortado: se sacaron `public key`, `private key: (hidden)` y `listening port`, y la clave del peer está abreviada. Los `ping` contestaron los tres, el primero en 3,3 ms (el apretón de manos) y los otros en 1,5 ms. La ruta `10.8.0.0/24 dev wg0` se agrega sola, y `ip -br a show wg0` muestra el estado `UNKNOWN`, normal en esta interfaz. En la Debian no aparecen `endpoint` ni `latest handshake` hasta que llega el primer paquete. `wg show` no muestra el handshake hasta que se manda algo: un `ping` lo provoca.

---

<a id="que_el_tunel_arranque_solo"></a>

### Que el túnel arranque solo

```text
$ sudo wg-quick down wg0
$ sudo systemctl enable --now wg-quick@wg0
$ systemctl is-active wg-quick@wg0
active
```

El servicio queda `active (exited)`: `wg-quick` termina después de crear la interfaz y no hay proceso.

Una u otra forma, no las dos: con el túnel arriba por `wg-quick up`, un segundo `up` dice `'wg0' already exists`.

Para bajarlo: `sudo systemctl disable --now wg-quick@wg0`.

> **Nota docente:** de `wireguard-reinicio-2026-11-29.txt` y `wireguard-tunel-2026-11-29.txt`. Tras reiniciar las dos VM, `wg0` volvió solo en las dos. En la Debian, la dirección de `enp0s8` puesta con `ip` se pierde al reiniciar y el túnel no llega: se resuelve con `/etc/network/interfaces.d/redcurso` (`auto enp0s8`, `iface enp0s8 inet static`, `address 192.168.50.10/24`). En Rocky, `nmcli` ya es persistente. Después de reiniciar, la Rocky tarda unos segundos en renegociar: un `ping` largo (se probó con `-c 25`) terminó con 0 % de pérdida. `disable --now` deja `Device "wg0" does not exist`; `systemctl stop` también baja la interfaz. Que un `disable` sin `--now` la deje arriba es lo esperable pero no se comprobó (sin probar). Los laboratorios quedan sin limpieza, con la nota de cómo bajar el túnel.

---

<a id="firewall_y_vpn_el_51820"></a>

### Firewall y VPN: el 51820

La VPN agrega una puerta, el 51820/udp. Con ufw activo en la Debian y sin esa regla, el túnel sube sin errores y no pasa nada: `ping` sin respuesta, sin `latest handshake`.

La explicación está en el firewall:

```text
$ sudo journalctl -k | grep 51820
... [UFW BLOCK] IN=enp0s8 ... SRC=192.168.50.20
    DST=192.168.50.10 ... PROTO=UDP SPT=56773 DPT=51820
$ sudo ufw allow 51820/udp
Rule added
Rule added (v6)
```

Ahora el `ping` contesta y `wg show` muestra el handshake. WireGuard no avisa del bloqueo.

En el laboratorio, además, nginx queda abierto solo para lo que llega por el túnel.

> **Nota docente:** de `wireguard-firewall-2026-11-29.txt`. El `UFW BLOCK` se recortó (se sacaron `OUT`, `MAC`, `LEN`, `TTL` y otros campos, como en la clase 22) y se partió en dos renglones. Sin la regla, `wg show` en Rocky mostró `transfer: 0 B received, 148 B sent`. Con ella, el `ping` tardó entre 2,3 y 2,5 ms y el handshake apareció a los 3 segundos. Antes de activar ufw se bajó y se subió el túnel en las dos VM, para que el primer paquete al 51820 fuera una conexión nueva; si el túnel ya estaba establecido cuando se activa ufw, no se probó si sigue pasando (sin probar). Rocky: `firewall-cmd --get-zone-of-interface=wg0` dijo `no zone`: el tráfico que entra por `wg0` se evalúa con la zona por default, y desde la Debian el 22 de la Rocky conectó y el 8080 dio el rechazo de firewalld (clase 22). Una zona propia para `wg0` queda sin probar. El servicio solo por el túnel salió de la teoría el 2026-11-30 y quedó para el Laboratorio 22.2: `sudo ufw allow in on wg0 to any port 80 proto tcp`, y desde Rocky `curl` a `192.168.50.10` da `000` y a `10.8.0.1`, `200` (mismo registro).

---

<a id="consultas_2"></a>

### Consultas

Repaso del bloque de VPN:

- Qué resuelve una VPN, y acceso remoto frente a sitio a sitio
- El túnel SSH frente a la VPN
- IPsec, OpenVPN y WireGuard
- Claves, peers, `AllowedIPs`, `Endpoint` y `ListenPort`
- `wg-quick up` y `wg show`
- `systemctl enable wg-quick@wg0`
- 51820/udp en el firewall

---

<a id="resumen"></a>

### Resumen

- Hardening es una revisión que se repite, con cinco preguntas: usuario, interfaz y puerto, permisos, registros y quién llega.
- Se mira qué escucha y qué arranca solo, cómo quedó sshd con `sshd -T` y quién tiene privilegios.
- fail2ban banea por jaula, filtro y acción, y se configura en `jail.local`.
- `lynis` y las guías dan una lista para revisar y un número para comparar. Kali, OpenVAS y Metasploit miran desde afuera, Snort vigila el tráfico y un honeypot muestra qué intentan los atacantes.
- Una VPN agrega una interfaz de red cifrada. WireGuard usa un par de claves por equipo.
- La clave privada con modo 600 y el 51820/udp abierto en el firewall.

---

<a id="labs_clase"></a>

### Actividad práctica: Laboratorios 22.1, 22.2 y 22.3

- Laboratorio 22.1: hardening corto en Debian. Recorrer la lista y apagar un servicio que no se usa.
- Laboratorio 22.2: WireGuard entre las dos VM, con nginx accesible solo por el túnel.
- Laboratorio 22.3 (opcional): fail2ban en Debian, con el ataque desde Rocky.

[Laboratorio 22.1: hardening corto en Debian](https://github.com/kity-linuxero/linux410-labs/blob/main/lab22/lab22.1.md)

[Laboratorio 22.2: WireGuard entre las dos VM](https://github.com/kity-linuxero/linux410-labs/blob/main/lab22/lab22.2.md)

[Laboratorio 22.3: fail2ban (opcional)](https://github.com/kity-linuxero/linux410-labs/blob/main/lab22/lab22.3.md)

> **Nota docente:** enlaces previstos: los laboratorios todavía no existen y las direcciones siguen el formato de los de la clase 22 (`lab21/lab21.1.md`). La numeración sigue la de los laboratorios, que va una atrás de la de las clases. Qué dejó la preparación para armarlos (`material-docente.md`): el 22.1 tiene que leer lo que encuentra y no suponer un estado (la Debian de fábrica no tiene ufw, nginx, `unattended-upgrades` ni `lynis`); no conviene que apague `PasswordAuthentication`. El 22.2, sin ufw, pide decidir entre instalar ufw o `listen 10.8.0.1:80`; en la Debian hay que dejar la dirección de `enp0s8` persistente. El 22.3 se ataca desde Rocky, nunca desde la laptop. Cada laboratorio tiene que andar aunque no se hayan hecho los anteriores. Quedan sin limpieza, con una nota de cómo bajar el túnel.

---

<a id="consultas_3"></a>

### Consultas

Para cerrar el curso:

- Lo que quedó pendiente de las clases anteriores
- Los laboratorios 22.1, 22.2 y 22.3
- El TP final del 2026-12-04

---

<a id="referencias"></a>

### Referencias

- Ayuda local: `man sshd_config`, `man ufw`, `man firewall-cmd`, `man fail2ban-client`, `man wg`, `man wg-quick`, `man lynis`.
- Documentación de WireGuard: [https://www.wireguard.com/quickstart/](https://www.wireguard.com/quickstart/).
- Guías: [https://www.cisecurity.org/cis-benchmarks](https://www.cisecurity.org/cis-benchmarks) y [https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/index](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/index).
- Copy Fail: [https://copy.fail/](https://copy.fail/) y [https://kb.cert.org/vuls/id/260001](https://kb.cert.org/vuls/id/260001).
- Repositorios: [Kali](https://gitlab.com/kalilinux), [OpenVAS](https://github.com/greenbone/openvas-scanner), [Metasploit](https://github.com/rapid7/metasploit-framework), [Snort](https://github.com/snort3/snort3), [CrowdSec](https://github.com/crowdsecurity/crowdsec) y [Cowrie](https://github.com/cowrie/cowrie).
- Herramientas: [https://www.kali.org/tools/](https://www.kali.org/tools/), [https://www.greenbone.net/en/](https://www.greenbone.net/en/) y [https://www.snort.org/](https://www.snort.org/).

> **Nota docente:** las páginas man no se verificaron una por una en las VM; `lynis(8)` y `wg(8)` se citan de la documentación. Las direcciones web se abrieron el 2026-11-29 y 2026-11-30: CIS, RHEL, WireGuard, CERT, copy.fail, Kali, Greenbone y Snort responden.

---

<a id="fin"></a>


