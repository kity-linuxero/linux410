<a id="inicio"></a>

# Administración de servidores GNU/Linux

## Clase 19: Resolución de nombres y DNS

Módulo 2: Administración de Servidores

---

<a id="index"></a>

### Temas de la clase 19

- [Qué es el DNS](#que_es_el_dns)
- [Registros](#registros)
- [Consultar el DNS](#consultar_el_dns)
- [Un servidor DNS propio](#un_servidor_dns_propio)
- [Actividades prácticas y laboratorios](#labs)

[Exportar a PDF](../clase19.html?print-pdf)

---

<a id="objetivos_de_la_clase"></a>

### Objetivos de la clase

Al finalizar vas a poder:

- Explicar el camino de una consulta DNS, desde tu equipo hasta el servidor que tiene la respuesta.
- Consultar registros con `dig` y `host` y leer lo que devuelven.
- Dejar un servidor DNS con una zona propia para la red del laboratorio.
- Diagnosticar por qué un nombre no resuelve.

---

<a id="lo_que_ya_vimos"></a>

### Lo que ya vimos

- [Clase 17](../clase17.html#/puerta_de_enlace_y_dns): el DNS traduce nombres a direcciones. En la VM es `10.0.2.3`.
- [Clase 17](../clase17.html#/archivos_de_resolucion): `/etc/hosts` y `/etc/resolv.conf`.
- [Clase 17](../clase17.html#/probar_la_resolucion): `getent hosts`, y que `/etc/hosts` se consulta antes que el DNS.
- [Clase 17](../clase17.html#/puertos): el puerto 53, en UDP y TCP.
- [Clase 10](../clase10.html#/administrar_un_servicio) y [clase 14](../clase14.html#/por_programa_y_por_texto): `systemctl` y `journalctl -u`.

> **Nota docente:** en la clase 17 nos quedamos del lado del cliente y prometimos `dig` y `host` para hoy. Abre el tramo de servicios de red: es el primer servicio que instalamos para que lo usen otros equipos.

---

<a id="que_es_el_dns"></a>

## Qué es el DNS

---

<a id="nombres_en_lugar_de_numeros"></a>

### Nombres en lugar de direcciones IP

Los equipos se comunican por dirección IP. Las personas recordamos nombres.

Con pocas máquinas alcanza `/etc/hosts`, pero hay que copiarlo en cada equipo y corregirlo en todos cuando algo cambia.

El DNS (*Domain Name System*) es una agenda compartida: una base de datos repartida entre muchos servidores, que cualquier equipo puede consultar.

- Traduce nombres a direcciones. También dice quién recibe el correo de un dominio, o qué nombre tiene una dirección.
- Ningún servidor tiene la agenda completa. Cada organización administra su parte.

> **Nota docente:** así empezó Internet: un archivo `HOSTS.TXT` que se descargaba de un servidor central. Dejó de servir cuando la red creció, y en los años ochenta se diseñó el DNS. Si preguntan por la norma, son los RFC 1034 y 1035.

---

<a id="como_se_lee_un_nombre"></a>

### Cómo se lee un nombre

De derecha a izquierda: `linux.idepba.com.ar.`

| Parte | Qué es | Quién la administra |
| --- | --- | --- |
| `.` (el punto final) | la raíz | IANA; 13 servidores raíz, de la `a` a la `m` |
| `ar` | dominio de nivel superior | NIC Argentina |
| `com.ar` | la zona donde se registran dominios | NIC Argentina |
| `idepba.com.ar` | el dominio | quien lo registró |
| `linux` | un nombre dentro del dominio | quien administra `idepba.com.ar` |

El nombre completo, con el punto final, se llama FQDN. Casi siempre el punto se omite; en la configuración de BIND importa.

> **Nota docente:** diagrama propuesto, sin hacer: el árbol de nombres con este ejemplo. Los 13 servidores raíz son nombres (`a.root-servers.net` a `m.root-servers.net`); detrás de cada uno hay muchas máquinas repartidas por el mundo. La lista está en [IANA](https://www.iana.org/domains/root/servers). Los dominios `.ar` se registran en [NIC Argentina](https://nic.ar/).

---

<a id="zonas_y_delegacion"></a>

### Zonas y delegación

Cada nivel conoce solo al que le sigue.

- La raíz sabe qué servidores atienden `ar`.
- Los de `ar` saben qué servidores atienden `idepba.com.ar`.
- Los de `idepba.com.ar` tienen el dato de `linux`.

Pasarle a otro la responsabilidad de una parte del árbol se llama delegar. La parte que administra un servidor es su zona.

Registrar un dominio es conseguir esa delegación: decirle a NIC Argentina qué servidores van a responder por él.

> **Nota docente:** candidata a salir si hay que acortar. La idea de zona se necesita más adelante, cuando armamos `curso.internal`.

---

<a id="dos_trabajos_distintos"></a>

### DNS Recursivo y autoritativo

- Un servidor autoritativo tiene los datos de una zona. Responde por lo suyo y por nada más.
- Un servidor recursivo, o resolutor, no tiene datos propios. Recibe la pregunta del cliente, recorre el árbol hasta dar con el autoritativo y guarda la respuesta un tiempo.

El `nameserver` de `/etc/resolv.conf` es un recursivo. Puede ser el del proveedor, el del router de casa o uno público como `1.1.1.1`, `8.8.8.8` o `9.9.9.9`.

En la VM es `10.0.2.3`: VirtualBox, que le pasa la pregunta al resolutor del anfitrión.

BIND puede hacer los dos trabajos, y hoy lo usamos para los dos.

> **Nota docente:** con anfitrión Windows, el `nameserver` de la VM puede ser otro: VirtualBox a veces entrega directamente los servidores DNS del anfitrión. Lo que vale es lo que muestra `cat /etc/resolv.conf`.

---

<a id="el_recorrido_de_una_consulta"></a>

### El recorrido de una consulta

Un programa pide `linux.idepba.com.ar`:

1. El sistema mira [`/etc/hosts`](../clase17.html#/archivos_de_resolucion). Si está ahí, termina.
2. Si no está, le pregunta al recursivo de [`/etc/resolv.conf`](../clase17.html#/archivos_de_resolucion).
3. El recursivo le pregunta a un servidor raíz, que contesta: «no lo tengo, `ar` lo atienden estos».
4. Le pregunta a uno de `ar`: «`idepba.com.ar` lo atienden estos».
5. Le pregunta al autoritativo de `idepba.com.ar`, que tiene el dato.
6. El recursivo le contesta al cliente y guarda la respuesta.

Si otro cliente pregunta lo mismo enseguida, el recursivo contesta con lo guardado y se saltea los pasos 3 a 5.

> **Nota docente:** el diagrama está en la diapositiva siguiente. En la práctica el recorrido completo pasa poco: los `NS` de `ar` y de `com.ar` tienen TTL de horas (7200 segundos el 2026-11-11), así que un resolutor con uso los tiene en la caché y va directo al autoritativo de `idepba.com.ar`. Desde la raíz se arranca con la caché vacía, como en un BIND recién instalado; el punto de partida es la lista de servidores raíz que trae el programa, que en Debian se incluye desde `named.conf.root-hints`. Sin esa lista no sabría a quién preguntar: para pedir los `NS` de `idepba.com.ar` hay que preguntárselo a la zona de arriba. `com.ar` es una zona aparte de `ar`, pero la atienden los mismos servidores, y por eso `ar` deriva directo a `idepba.com.ar`. Los resolutores actuales, BIND incluido, no le mandan el nombre completo a cada nivel: a la raíz le preguntan solo por `ar` (*QNAME minimization*, RFC 9156). Si la red deja salir al puerto 53, `dig +trace linux.idepba.com.ar` muestra el recorrido real, haciendo el trabajo del recursivo. En la red de la prueba no anduvo: los servidores raíz dieron `connection refused`. Conviene probarlo en el aula antes de mostrarlo.

---

<a id="recorrido_de_una_consulta"></a>

### Recorrido de una consulta

![Recorrido de una consulta: en tu equipo, un programa pide linux.idepba.com.ar y primero se mira /etc/hosts; si no está, la pregunta va al recursivo de /etc/resolv.conf, que tiene una caché; el recursivo le pregunta a la raíz, que contesta que ar lo atienden otros servidores; a los de ar, que derivan a los de idepba.com.ar; y al autoritativo de idepba.com.ar, que tiene el dato; la respuesta vuelve al equipo y queda en la caché](img/c19/recorrido-consulta.svg)

- La raíz y los servidores de `ar` no tienen el dato: dicen a quién preguntarle.
- El autoritativo de `idepba.com.ar` tiene la respuesta, y el recursivo la guarda.

> **Nota docente:** el diagrama muestra la caché vacía. Con `ar` y `com.ar` guardados, el recursivo empieza directamente por el paso 5.

---

<a id="cache_y_ttl"></a>

### Caché y TTL

Cada respuesta trae un TTL (*time to live*): los segundos que se puede guardar sin volver a preguntar.

- Con un TTL alto hay menos consultas, y un cambio tarda más en verse.
- Con un TTL bajo el cambio se ve rápido, y hay más consultas.
- También se guarda la respuesta «ese nombre no existe».

Por eso se dice que un cambio de DNS «tarda en propagarse»: cada recursivo sigue usando lo que tiene guardado hasta que vence el TTL.

> **Nota docente:** antes de mudar un servicio de dirección conviene bajar el TTL unos días antes. La caché está en el recursivo. Debian y Rocky servidor no guardan nada en el cliente; Ubuntu sí, con systemd-resolved.

---

<a id="consultas"></a>

### Consultas

Repaso de lo que vimos:

- Qué es el DNS y por qué no alcanza `/etc/hosts`
- Cómo se lee un nombre: zonas y delegación
- Servidor autoritativo y servidor recursivo
- El recorrido de una consulta
- Caché y TTL

---

<a id="registros"></a>

## Registros

---

<a id="que_guarda_una_zona"></a>

### Qué guarda una zona

Una zona es una lista de registros. Cada registro tiene cinco partes:

```text
debian.org.		3599	IN	A	151.101.2.132
```

| Parte | En el ejemplo | Qué es |
| --- | --- | --- |
| Nombre | `debian.org.` | de quién habla el registro |
| TTL | `3599` | cuántos segundos se puede guardar |
| Clase | `IN` | Internet; siempre es esta |
| Tipo | `A` | qué clase de dato es |
| Dato | `151.101.2.132` | el valor |

> **Nota docente:** la línea es real, de `dig debian.org`. El mismo formato sirve para leer una respuesta de `dig` y para escribir un archivo de zona.

---

<a id="tipos_de_registro"></a>

### Tipos de registro

| Tipo | Qué guarda | Ejemplo |
| --- | --- | --- |
| `A` | la dirección IPv4 de un nombre | `debian.org.` → `151.101.2.132` |
| `AAAA` | la dirección IPv6 de un nombre |  |
| `CNAME` | un alias: un nombre que lleva a otro nombre | `linux.idepba.com.ar.` → `kity-linuxero.github.io.` |
| `MX` | el servidor de correo del dominio, con su prioridad | `debian.org.` → `0 mailly.debian.org.` |
| `NS` | los servidores de nombres de la zona | `idepba.com.ar.` → `julio.ns.cloudflare.com.` |
| `TXT` | texto libre | `"v=spf1 include:_spf.debian.org ~all"` |
| `PTR` | el nombre de una dirección | `1.1.1.1` → `one.one.one.one.` |
| `SOA` | los datos de la zona: servidor principal, serial y tiempos | lo vemos al escribir la zona |

> **Nota docente:** todos los ejemplos son respuestas reales de la prueba. `AAAA` quedó sin ejemplo porque en el contenedor esa consulta no devolvió nada; se completa en la VM. `TXT` se usa para verificar que un dominio es tuyo y para decir qué servidores pueden mandar correo en su nombre (SPF). Si preguntan por el correo: `MX` es lo único que vemos hoy, y recordar que el curso no arma un servidor de correo.

---

<a id="consultar_el_dns"></a>

## Consultar el DNS

---

<a id="tres_herramientas"></a>

### Tres herramientas

- [`getent hosts`](https://manpages.debian.org/trixie/manpages/getent.1.es.html) resuelve como lo hacen los programas: primero `/etc/hosts` y después el DNS. La vimos en la [clase 17](../clase17.html#/probar_la_resolucion).
- [`host`](https://manpages.debian.org/trixie/bind9-host/host.1.en.html) hace una consulta DNS y contesta en pocas líneas.
- [`dig`](https://manpages.debian.org/trixie/bind9-dnsutils/dig.1.en.html) hace la misma consulta y muestra la respuesta completa. Es la herramienta de diagnóstico.

```text
$ host debian.org
debian.org has address 151.101.2.132
debian.org mail is handled by 0 mailly.debian.org.
```

`host` y `dig` le preguntan directo al DNS y no miran `/etc/hosts`. Si `getent hosts` da un resultado y `dig` da otro, la diferencia está en `/etc/hosts`.

En Debian vienen en los paquetes `bind9-host` y `bind9-dnsutils`. En Rocky, en `bind-utils`.

> **Nota docente:** la VM Debian ya los tiene (inventario de la clase 17); en la Rocky hay que instalar `bind-utils`. [`nslookup`](https://manpages.debian.org/trixie/bind9-dnsutils/nslookup.1.en.html) también viene en `bind9-dnsutils` y es lo que trae Windows; alcanza con nombrarlo. A mostrar en la VM: un nombre que esté en `/etc/hosts`, con `getent hosts` y con `dig`. La salida de `host` está recortada: trae cuatro direcciones y tres servidores de correo, porque sin pedirle nada más muestra los dos tipos. Un mismo nombre puede tener varias direcciones. Para un nombre que no existe dice `Host no-existe-este-nombre.debian.org not found: 3(NXDOMAIN)`.

---

<a id="leer_la_respuesta_de_dig"></a>

### Leer la respuesta de dig

```text
$ dig debian.org
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 28343
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;debian.org.			IN	A

;; ANSWER SECTION:
debian.org.		3599	IN	A	151.101.2.132
debian.org.		3599	IN	A	151.101.66.132
debian.org.		3599	IN	A	151.101.194.132
debian.org.		3599	IN	A	151.101.130.132

;; Query time: 2 msec
;; SERVER: 10.0.2.3#53(10.0.2.3) (UDP)
```

- `status` dice cómo salió la consulta. `NOERROR` es que hubo respuesta.
- `QUESTION` es lo que se preguntó y `ANSWER`, los registros que volvieron.
- `SERVER` es quién contestó: el `nameserver` de `/etc/resolv.conf`.

> **Nota docente:** salida recortada: se sacaron las primeras líneas, el bloque `OPT PSEUDOSECTION` y las de `WHEN` y `MSG SIZE`. En la prueba `SERVER` decía `127.0.0.11`. Las líneas que empiezan con `;` son comentarios de `dig`. `flags`: `rd` es que pedimos recursión y `ra`, que el servidor la ofrece; `aa` aparece más adelante, con nuestro servidor.

---

<a id="solo_lo_que_importa"></a>

### Resumen consulta dig

```text
$ dig +short debian.org
151.101.2.132
151.101.194.132
151.101.66.132
151.101.130.132
```

Después del nombre va el tipo de registro. Sin tipo, `dig` pide `A`.

```text
$ dig +short debian.org MX
0 muffat.debian.org.
0 mailly.debian.org.
0 mitropoulos.debian.org.
```

```text
$ dig +short debian.org NS
nsp.dnsnode.net.
dns4.easydns.info.
sec1.rcode0.net.
sec2.rcode0.net.
```

`+short` deja solo el dato. Sirve para mirar rápido y para usar en un script.

> **Nota docente:** el orden de las direcciones cambia entre una consulta y otra: el servidor las rota para repartir la carga. Si `+short` no imprime nada, no dice por qué; ahí se vuelve a la salida completa y se mira `status`.

---

<a id="alias_y_consulta_inversa"></a>

### Alias y consulta inversa

```text
$ dig +short linux.idepba.com.ar
kity-linuxero.github.io.
185.199.111.153
185.199.110.153
185.199.109.153
185.199.108.153
```

El sitio del curso es un alias (`CNAME`): el nombre lleva a otro nombre, y ese tiene las direcciones.

```text
$ dig +short -x 1.1.1.1
one.one.one.one.
```

`-x` pregunta al revés: qué nombre tiene una dirección. Es una consulta de tipo `PTR`.

> **Nota docente:** en la salida completa se ve la línea `linux.idepba.com.ar. 29 IN CNAME kity-linuxero.github.io.`, con un TTL de 29 segundos. Para la inversa `dig` arma el nombre `1.1.1.1.in-addr.arpa`: la dirección al revés dentro de un dominio especial. No toda dirección tiene `PTR`; lo carga quien administra el bloque de direcciones. Para que las direcciones de nuestra red tengan nombre haría falta una zona inversa en el servidor; queda como paso opcional del laboratorio.

---

<a id="el_ttl_baja"></a>

### El TTL baja

```text
$ dig +noall +answer debian.org
debian.org.		3599	IN	A	151.101.130.132
debian.org.		3599	IN	A	151.101.66.132

$ sleep 5; dig +noall +answer debian.org
debian.org.		3594	IN	A	151.101.194.132
debian.org.		3594	IN	A	151.101.66.132
```

Cinco segundos después, el TTL bajó cinco. La segunda respuesta salió de la caché del recursivo, que va descontando el tiempo que le queda.

`+noall +answer` muestra solo la sección de respuesta.

> **Nota docente:** salida recortada a dos de las cuatro direcciones. Candidata a salir si hay que acortar: se puede contar sobre la diapositiva «Leer la respuesta de dig». A comprobar en la VM que el proxy de VirtualBox se comporte igual.

---

<a id="que_contesto_el_servidor"></a>

### Qué contestó el servidor

| `status` | Qué significa | Qué mirar |
| --- | --- | --- |
| `NOERROR` | hubo respuesta | si `ANSWER` es 0, el nombre existe pero no tiene ese tipo de registro |
| `NXDOMAIN` | el nombre no existe | el nombre mal escrito, o falta en la zona |
| `SERVFAIL` | el servidor no pudo resolver | una zona con errores, o un reenviador que no contesta |
| `REFUSED` | el servidor no acepta consultas de ese cliente | la lista de clientes permitidos |

Y cuando no contesta nadie:

```text
;; communications error to 192.168.50.10#53: connection refused
```

El servicio está caído, la dirección está mal o hay un firewall en el medio.

> **Nota docente:** los cuatro `status` y el `connection refused` salieron en la prueba; este último con el servicio detenido, en la respuesta a `dig @192.168.50.10 rocky.curso.internal`, que además agrega `no servers could be reached`. Con una dirección donde no hay nadie, el mensaje es `timed out`. En la red de la prueba, `dig @1.1.1.1 debian.org` dio `connection refused`: esa red no deja salir al puerto 53 de servidores externos. Si en el aula pasa lo mismo, es un buen ejemplo. `dig @servidor nombre` le pregunta a ese servidor en lugar de al de `/etc/resolv.conf`; se explica en «Probar el servidor».

---

<a id="consultas_2"></a>

### Consultas

Repaso de lo que vimos:

- Las partes de un registro y los tipos más comunes
- `getent hosts`, `host` y `dig`
- Leer la respuesta de `dig`
- `+short`, consulta por tipo e inversa con `-x`
- `NOERROR`, `NXDOMAIN`, `SERVFAIL` y `REFUSED`

---

<a id="un_servidor_dns_propio"></a>

## Un servidor DNS propio

---

<a id="para_que_un_servidor_propio"></a>

### Para qué un servidor propio

- Los equipos de la red interna tienen nombre sin tocar `/etc/hosts` en cada uno.
- Hay una caché cerca: lo que ya se preguntó no vuelve a salir a Internet.
- Decidimos a quién se le responde.

BIND 9 es el servidor DNS clásico y lo traen todas las distribuciones. Lo desarrolla el ISC (*Internet Systems Consortium*), una organización sin fines de lucro. El programa se llama `named`.

No es el único: en la diapositiva siguiente hay otros.

> **Nota docente:** BIND es el que pide la currícula. El ISC también opera uno de los servidores raíz (`f.root-servers.net`) y desarrolla Kea, un servidor DHCP. Un ejemplo cercano de DNS interno: la intranet o las impresoras de una oficina, que tienen nombre adentro y no existen afuera.

---

<a id="otros_servidores_dns"></a>

### Otros servidores DNS

| Servidor | Para qué sirve |
| --- | --- |
| [Unbound](https://github.com/NLnetLabs/unbound) | Solo recursivo: resuelve para los clientes, guarda en caché y valida DNSSEC. No es para publicar zonas. |
| [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) | DNS y DHCP livianos para redes chicas. Está dentro de muchos routers hogareños y de Pi-hole. |
| [PowerDNS](https://github.com/PowerDNS/pdns) | Autoritativo y recursivo, como programas separados. Las zonas pueden estar en una base de datos; lo usan proveedores de hosting. |
| [Technitium DNS](https://github.com/TechnitiumSoftware/DnsServer) | Autoritativo y recursivo con panel web, bloqueo de publicidad, DoT y DoH. Corre en Linux, Windows y Docker. |
| [CoreDNS](https://github.com/coredns/coredns) | Se arma con plugins. Es el DNS interno de Kubernetes. |
| [NextDNS](https://github.com/nextdns/nextdns) | Servicio en la nube que filtra publicidad, rastreadores y sitios maliciosos. En GitHub está el cliente que se instala en el equipo o el router. |

> **Nota docente:** cada nombre lleva a su repositorio. dnsmasq no está en GitHub: el código se publica en el sitio de su autor, que es el enlace. Unbound es el resolutor que usan FreeBSD y OpenBSD de fábrica, y Pi-hole lo recomienda como recursivo propio. NextDNS no se instala como servidor: es un resolutor público con filtros, en la línea de `1.1.1.1` o `9.9.9.9`. Hoy instalamos BIND porque hace los dos trabajos y es el que pide la currícula.

---

<a id="lo_que_vamos_a_armar"></a>

### Lo que vamos a armar

| Equipo | Dirección | Papel | Nombres |
| --- | --- | --- | --- |
| Debian | `192.168.50.10` | servidor DNS | `debian`, `ns` y el alias `www` |
| Rocky | `192.168.50.20` | cliente | `rocky` |

- La zona es `curso.internal`, sobre la [red interna](../clase17.html#/diseno_de_red_de_labs) de las VM.
- Lo que sea de esa zona lo responde nuestro servidor. El resto lo reenvía.

`.internal` está reservado para redes privadas: nunca va a existir en Internet. `.local` no conviene, porque lo usa otro mecanismo de nombres.

> **Nota docente:** diagrama propuesto, sin hacer: las dos VM, la zona y la flecha del reenvío. La reserva de `.internal` es una [resolución de ICANN](https://www.icann.org/en/board-activities-and-meetings/materials/approved-resolutions-special-meeting-of-the-icann-board-29-07-2024-en) de julio de 2024. `.local` lo usa mDNS, el descubrimiento automático de equipos e impresoras. El nombre de la zona y cuál VM es el servidor están para decidir en el plan. El servidor es Debian porque Rocky tiene firewalld activo y habría que abrir el 53, tema de la clase 22.

---

<a id="instalar_bind"></a>

### Instalar BIND

```text
$ sudo apt install bind9
$ named -v
BIND 9.20.30-1~deb13u1-Debian (Stable Release) <id:>
```

```text
$ sudo ss -tulpn | grep ':53 '
udp   UNCONN 0      0          127.0.0.1:53         0.0.0.0:*
udp   UNCONN 0      0      192.168.50.10:53         0.0.0.0:*
udp   UNCONN 0      0          10.0.2.15:53         0.0.0.0:*
tcp   LISTEN 0      10         127.0.0.1:53         0.0.0.0:*
tcp   LISTEN 0      10     192.168.50.10:53         0.0.0.0:*
tcp   LISTEN 0      10         10.0.2.15:53         0.0.0.0:*
```

- El servicio se llama `named` y corre con el usuario `bind`.
- Queda escuchando en el puerto 53, en UDP y TCP, en todas las direcciones del equipo.
- Recién instalado ya resuelve nombres de Internet para los equipos de sus redes.

> **Nota docente:** salida de `ss` sin las líneas de IPv6, reordenada y sin la columna del proceso; `10.0.2.15` era `192.168.60.10` en el contenedor. `named.service` tiene el alias `bind9.service`, arranca con `named -f -u bind` y también abre el 953 solo en `127.0.0.1`, para `rndc`. En el contenedor no hay systemd: `systemctl status named` y el arranque automático se comprueban en la VM. Las consultas comunes van por UDP; TCP se usa para respuestas grandes y para copiar zonas entre servidores. La tercera viñeta es el comportamiento documentado (recursión permitida para `localnets` y `localhost`); en la red de la prueba no se pudo ver porque el puerto 53 hacia afuera está cerrado.

---

<a id="donde_esta_la_configuracion"></a>

### Dónde está la configuración

```text
$ ls -l /etc/bind
-rw-r--r-- 1 root bind 455 Oct 20 15:22 named.conf
-rw-r--r-- 1 root bind  42 Oct 20 15:22 named.conf.local
-rw-r--r-- 1 root bind  43 Oct 20 15:22 named.conf.options
-rw-r--r-- 1 root bind 116 Oct 20 15:22 named.conf.root-hints
-rw-r----- 1 bind bind 100 Nov 11 02:02 rndc.key
```

- [`named.conf`](https://manpages.debian.org/trixie/bind9/named.conf.5.en.html) solo incluye a los otros tres. No se toca.
- `named.conf.options`: las opciones generales del servidor.
- `named.conf.local`: nuestras zonas.

Cada instrucción termina con punto y coma, también las que cierran con llave.

> **Nota docente:** en Debian 13 el directorio trae menos archivos que en versiones anteriores: no están `named.conf.default-zones` ni los `db.local`, `db.127` y demás, que aparecen en muchos tutoriales. `named.conf.options` trae una sola opción, `directory "/var/cache/bind"`. `rndc.key` es la clave con la que `rndc` le da órdenes a `named`. En Rocky el paquete es `bind`, todo va en un solo archivo, `/etc/named.conf`, las zonas en `/var/named/` y el usuario es `named`; de fábrica escucha solo en `127.0.0.1` y firewalld tiene cerrado el 53. Lo de Rocky sale de la documentación, sin probar en la VM.

---

<a id="reenviar_lo_que_no_es_nuestro"></a>

### Reenviar lo que no es nuestro

En `/etc/bind/named.conf.options`:

```text
options {
    directory "/var/cache/bind";

    forwarders { 10.0.2.3; };
};
```

Un reenviador (*forwarder*) es otro resolutor al que nuestro servidor le pasa las preguntas que no puede contestar solo. Guarda la respuesta y la entrega.

- Ponemos el `nameserver` que ya figura en `/etc/resolv.conf` de la VM.
- Sin `forwarders`, BIND recorre el árbol por su cuenta desde la raíz. Para eso necesita salir al puerto 53 de Internet, y muchas redes no lo permiten.

> **Nota docente:** en la prueba, con `1.1.1.1` y `9.9.9.9` como reenviadores, y también sin reenviadores, las consultas a Internet dieron `SERVFAIL`: esa red rechaza el puerto 53 hacia afuera. Con el resolutor de la red como reenviador anduvo. Falta repetirlo en la VM con `10.0.2.3`. Si ahí diera `SERVFAIL`, mirar la validación DNSSEC, que viene activa (`dnssec-validation auto`): con un reenviador que no devuelve las firmas hay que ponerla en `no`. En el contenedor funcionó con las dos. Con el reenviador caído, lo de la zona propia sigue respondiendo y lo demás da `SERVFAIL` después de unos segundos.

---

<a id="declarar_la_zona"></a>

### Declarar la zona

En `/etc/bind/named.conf.local` se le dice a BIND que tiene una zona y en qué archivo están sus registros:

```text
zone "curso.internal" {
    type primary;
    file "/etc/bind/db.curso.internal";
};
```

- `type primary`: este servidor tiene la copia original de la zona.
- `file`: el archivo de zona, que escribimos a continuación.

> **Nota docente:** en documentación más vieja `primary` aparece como `master` y el secundario como `slave`; BIND acepta los dos. El nombre `db.algo` es una costumbre. En Debian las zonas propias van en `/etc/bind/`; `/var/cache/bind` es para las que el servidor copia de otro.

---

<a id="el_archivo_de_zona"></a>

### El archivo de zona

`/etc/bind/db.curso.internal`:

```text
$TTL 3600
@       IN  SOA  ns.curso.internal. admin.curso.internal. (
                 2026111001 ; serial
                 3600       ; refresh
                 900        ; retry
                 604800     ; expire
                 3600 )     ; TTL negativo

@       IN  NS     ns.curso.internal.
ns      IN  A      192.168.50.10
debian  IN  A      192.168.50.10
rocky   IN  A      192.168.50.20
www     IN  CNAME  debian
```

- `$TTL` es el TTL de los registros que no indican uno. `@` es el nombre de la zona.
- `SOA` abre la zona: el servidor principal, el correo de quien la administra y el serial.
- `NS` dice qué servidor atiende la zona. Después va un registro por nombre.

> **Nota docente:** el correo va con punto en lugar de arroba: `admin.curso.internal.` es `admin@curso.internal`. Los cuatro tiempos del `SOA` son para los servidores secundarios, salvo el último, que es cuánto se guarda un «no existe». Para la clase alcanza con decir que se copian tal cual. El `;` empieza un comentario. `www` queda como alias de `debian`: puede servir para el sitio de la clase 20.

---

<a id="el_punto_final_y_el_serial"></a>

### El punto final y el serial

Un nombre sin punto final se completa con el nombre de la zona. `debian` es `debian.curso.internal.`

Si falta el punto en un nombre completo, se completa igual:

```text
www     IN  CNAME  debian.curso.internal
```

```text
$ dig @192.168.50.10 +noall +answer www.curso.internal
www.curso.internal.	3600	IN	CNAME	debian.curso.internal.curso.internal.
```

El serial es el número de versión de la zona. Se sube en cada cambio. La costumbre es fecha y contador: `2026111001`.

> **Nota docente:** probado: con ese `CNAME` sin punto, `named-checkzone` dice `OK` y la consulta termina en `NXDOMAIN`. En un `NS` sin punto sí avisa: `NS 'ns.curso.internal.curso.internal' has no address records`. Sobre el serial: en un servidor solo, un registro nuevo se carga al recargar aunque el serial no cambie, y `named` deja en el log `zone serial (2026111001) unchanged. zone may fail to transfer to secondaries`. Los secundarios miran el serial para saber si tienen que copiar la zona de nuevo. Conviene subirlo siempre, por hábito, y no decir que sin eso el cambio no se aplica.

---

<a id="comprobar_y_recargar"></a>

### Comprobar y recargar

```text
$ sudo named-checkconf
$ sudo named-checkzone curso.internal /etc/bind/db.curso.internal
zone curso.internal/IN: loaded serial 2026111001
OK
$ sudo systemctl reload named
```

- [`named-checkconf`](https://manpages.debian.org/trixie/bind9-utils/named-checkconf.1.en.html) revisa la configuración. Si está bien, no imprime nada.
- [`named-checkzone`](https://manpages.debian.org/trixie/bind9-utils/named-checkzone.1.en.html) revisa un archivo de zona.
- Es el mismo hábito que `sshd -t` en la [clase 18](../clase18.html#/comprobar_y_recargar): comprobar antes de recargar.

Con un error, dicen el archivo y la línea:

```text
/etc/bind/named.conf.local:3: missing ';' before 'file'
```

> **Nota docente:** los dos errores más comunes, probados: el punto y coma que falta, y una dirección mal escrita en la zona (`near '192.168.50.300': bad dotted quad`). `named-checkconf -z` revisa la configuración y todas las zonas de una vez. Si se recarga con un error en la zona, `named` sigue sirviendo la versión anterior y lo anota en el log. Si en cambio se reinicia el servicio, esa zona no carga y sus nombres dan `SERVFAIL`. `systemctl reload named` ejecuta `rndc reload`. En el contenedor se corrió como root; ver en la VM si `named-checkconf` necesita `sudo`.

---

<a id="probar_el_servidor"></a>

### Probar el servidor

```text
$ dig @192.168.50.10 rocky.curso.internal
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 21774
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
rocky.curso.internal.	3600	IN	A	192.168.50.20

;; Query time: 1 msec
;; SERVER: 192.168.50.10#53(192.168.50.10) (UDP)
```

```text
$ dig @192.168.50.10 +short www.curso.internal
debian.curso.internal.
192.168.50.10
```

- `@192.168.50.10` le pregunta a nuestro servidor.
- En `flags` aparece `aa` (*authoritative answer*): el servidor responde con datos propios.
- El alias `www` lleva a `debian`, y de ahí sale la dirección.

> **Nota docente:** salida recortada. Un nombre que no está en la zona da `NXDOMAIN`, también con `aa`: el servidor sabe que no existe porque la zona es suya.

---

<a id="lo_que_no_es_de_la_zona"></a>

### Lo que no es de la zona

```text
$ dig @192.168.50.10 debian.org
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1
debian.org.		3599	IN	A	151.101.66.132
;; Query time: 15 msec
```

Cinco segundos después:

```text
$ dig @192.168.50.10 debian.org
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1
debian.org.		3594	IN	A	151.101.130.132
;; Query time: 2 msec
```

- No está `aa`: la respuesta no es propia, vino del reenviador.
- La segunda vez contesta más rápido y con menos TTL. Salió de la caché de nuestro servidor.

> **Nota docente:** salidas recortadas a las líneas de `flags`, una dirección y el tiempo. En la prueba el reenviador era el resolutor de la red y la validación DNSSEC estaba en `no`; con `auto` la respuesta trae además la marca `ad` y el TTL que entrega el reenviador.

---

<a id="usar_el_servidor_desde_el_cliente"></a>

### Usar el servidor desde el cliente

En el cliente, `/etc/resolv.conf` apunta a nuestro servidor:

```text
search curso.internal
nameserver 192.168.50.10
```

```text
$ getent hosts debian
192.168.50.10   debian.curso.internal
$ getent hosts www
192.168.50.10   debian.curso.internal www.curso.internal
$ getent hosts debian.org
151.101.2.132   debian.org
```

- `nameserver` es a quién se le pregunta.
- `search` es el dominio que se agrega a los nombres cortos: `debian` pasa a ser `debian.curso.internal`.
- Ahora todo lo que resuelve el cliente pasa por nuestro servidor, lo interno y lo de Internet.

> **Nota docente:** salida de `debian.org` recortada a una dirección. `/etc/resolv.conf` no se edita a mano en forma duradera: en Rocky lo escribe NetworkManager y en Debian, dhcpcd ([clase 17](../clase17.html#/archivos_de_resolucion)). En el laboratorio se configura con `nmcli`; falta probarlo. `host` y `getent hosts` usan `search`; `dig` no, salvo con `+search`. Si en `/etc/hosts` quedaron las líneas `debian` y `rocky` del laboratorio anterior, tapan al DNS.
>
> Si `/etc/resolv.conf` tiene otro `nameserver` antes que el nuestro, los nombres de `curso.internal` dan `NXDOMAIN`: el segundo servidor se consulta solo si el primero no contesta, no cuando dice que el nombre no existe (probado en contenedores). Mucha gente toma esa lista por lugares donde buscar, y es un respaldo. En Rocky, con las dos placas, NetworkManager puede dejar los dos servidores; hay que verlo al probar el laboratorio.

---

<a id="a_quien_le_responde"></a>

### A quién le responde

Un resolutor que le contesta a cualquiera es un resolutor abierto. Sirve para atacar a otros: alguien manda consultas chicas con la dirección de la víctima como remitente, y el servidor le manda a ella respuestas grandes.

```text
options {
    directory "/var/cache/bind";
    forwarders { 10.0.2.3; };

    allow-query { 127.0.0.1; 192.168.50.0/24; };
    allow-recursion { 127.0.0.1; 192.168.50.0/24; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.50.10; };
};
```

- `allow-query` y `allow-recursion`: quién puede preguntar, y por quién salimos a buscar afuera.
- `allow-transfer { none; }`: nadie puede copiarse la zona entera.
- `listen-on`: en qué direcciones escucha, como vimos en la [clase 17](../clase17.html#/escuchar_solo_donde_hace_falta).

> **Nota docente:** es la frase de seguridad del programa: un resolutor abierto es un problema para terceros, además de propio. El ataque se llama amplificación. BIND de fábrica ya limita la recursión a las redes del propio servidor y no deja transferir zonas; escribirlo deja la decisión a la vista. La prueba se hizo con una `acl` llamada `redcurso` en lugar de repetir las direcciones, y además con `listen-on-v6 { none; };`, que en las VM con IPv6 apagado no hace falta. `named-checkconf` y `reload` después del cambio.
>
> Desde un equipo fuera de la lista, el servidor contesta `status: REFUSED` con `EDE: 18 (Prohibited)`, y en el log queda `query (cache) 'debian.org/A/IN' denied` (probado en contenedores, desde otra red; en las VM no hay un tercer equipo). Después de `listen-on`, `sudo ss -tuln | grep ':53 '` ya no muestra la dirección de la placa NAT, y desde esa red la conexión da `connection refused`. Las cinco preguntas del programa, con BIND: corre como `bind`; escucha en el 53 de `127.0.0.1` y `192.168.50.10`; los archivos de `/etc/bind` son de `root`, grupo `bind`, y `rndc.key` solo lo lee `bind`; registra en el journal (`journalctl -u named`); quién llega lo deciden `allow-query`, `listen-on` y, en la clase 22, el firewall.

---

<a id="que_mas_existe"></a>

### Otras cuestiones de DNS

Hoy solo los nombramos:

- Servidor secundario: otro servidor que copia la zona del primario, para que el nombre siga resolviendo si uno se cae. Para eso está el serial.
- DNSSEC: firma los registros, para que una respuesta falsa se pueda detectar.
- DoT y DoH: cifran la consulta entre el equipo y el resolutor. El DNS común viaja en texto plano.
- Listas con nombre (`acl`): se define una vez la lista de direcciones y se usa en `allow-query`, `allow-recursion` y las demás opciones.
- En Ubuntu, `/etc/resolv.conf` muestra `127.0.0.53`. Es systemd-resolved, un resolutor local con caché; se consulta con `resolvectl status`.

> **Nota docente:** cubre los «métodos de securización DNS» de la currícula, sin práctica. Candidata a salir si hay que acortar. DoT es DNS sobre TLS (puerto 853) y DoH, DNS sobre HTTPS (puerto 443). Si preguntan por Pi-hole o por bloquear publicidad: es un DNS que responde «no existe» para una lista de nombres.

---

<a id="consultas_3"></a>

### Consultas

Repaso de lo que vimos:

- Instalar BIND y dónde está la configuración
- Reenvío, declaración de la zona y archivo de zona
- Comprobar antes de recargar
- Probar con `dig @` y la marca `aa`
- El cliente: `nameserver` y `search`
- A quién le responde el servidor

---

<a id="resumen"></a>

### Resumen

- El DNS es una base de datos repartida. Un recursivo recorre el árbol por el cliente y guarda las respuestas el tiempo que dice el TTL.
- Los registros más comunes: `A`, `AAAA`, `CNAME`, `MX`, `NS`, `TXT` y `PTR`.
- [`dig`](https://manpages.debian.org/trixie/bind9-dnsutils/dig.1.en.html) y [`host`](https://manpages.debian.org/trixie/bind9-host/host.1.en.html) le preguntan directo al DNS. `dig @servidor` elige a quién, y `status` dice cómo salió.
- BIND: opciones en `named.conf.options`, zonas en `named.conf.local`, un archivo por zona. [`named-checkconf`](https://manpages.debian.org/trixie/bind9-utils/named-checkconf.1.en.html) y [`named-checkzone`](https://manpages.debian.org/trixie/bind9-utils/named-checkzone.1.en.html) antes de recargar.
- Un servidor DNS responde solo a su red.

---

<a id="labs"></a>

## Actividades prácticas y laboratorios

---

<a id="labs_clase"></a>

### Actividad práctica: Laboratorio 18

- Armar la red interna entre las VM con el script.
- Consultar nombres de Internet con `dig` y `host`.
- Instalar BIND en Debian y configurar el reenvío.
- Crear la zona `curso.internal`, comprobarla y recargar.
- Desde Rocky: consultar al servidor y usarlo para resolver.
- Encontrar un error puesto a propósito en la zona.
- Al final, deshacer todo.

[Laboratorio 18: Resolución de nombres y DNS](https://github.com/kity-linuxero/linux410-labs/blob/main/lab18/lab18.md)

> **Nota docente:** el laboratorio no está escrito ni probado; los pasos son los del plan y la ruta es la prevista. Sin depender de laboratorios anteriores: solo Debian con SSH y la OVA de Rocky.

---

<a id="referencias"></a>

### Referencias

- Ayuda local: [`man dig`](https://manpages.debian.org/trixie/bind9-dnsutils/dig.1.en.html), [`man host`](https://manpages.debian.org/trixie/bind9-host/host.1.en.html), [`man named.conf`](https://manpages.debian.org/trixie/bind9/named.conf.5.en.html), [`man named-checkconf`](https://manpages.debian.org/trixie/bind9-utils/named-checkconf.1.en.html), [`man named-checkzone`](https://manpages.debian.org/trixie/bind9-utils/named-checkzone.1.en.html), [`man rndc`](https://manpages.debian.org/trixie/bind9-utils/rndc.8.en.html), [`man resolv.conf`](https://manpages.debian.org/trixie/manpages/resolv.conf.5.es.html).
- BIND 9: [manual de referencia del administrador](https://bind9.readthedocs.io/en/stable/).
- Debian: [servidores de nombres de dominio](https://www.debian.org/doc/manuals/debian-handbook/sect.domain-name-servers.es.html), en el manual del administrador de Debian.

---

<a id="fin"></a>


