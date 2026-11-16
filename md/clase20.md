<a id="inicio"></a>

# Administración de servidores GNU/Linux

## Clase 20: Contenedores con Docker y Podman

Módulo 2: Administración de Servidores

---

<a id="index"></a>

### Temas de la clase 20

- [Qué es un contenedor](#que_es_un_contenedor)
- [La familia de contenedores](#la_familia_de_contenedores)
- [Imágenes y contenedores](#imagenes_y_contenedores)
- [Docker](#docker)
- [Podman](#podman)
- [Seguridad](#seguridad)
- [Actividades prácticas y laboratorios](#labs)

[Exportar a PDF](../clase20.html?print-pdf)

---

<a id="objetivos_de_la_clase"></a>

### Objetivos de la clase

Al finalizar vas a poder:

- Explicar qué es un contenedor y en qué se diferencia de una máquina virtual.
- Ubicar a LXC, Docker, Podman y los CT de Proxmox.
- Levantar un servicio en un contenedor con Docker o con Podman y publicarlo en un puerto.
- Saber dónde quedan sus datos y sus logs.
- Reconocer los riesgos básicos de usar contenedores.

---

<a id="lo_que_ya_vimos"></a>

### Lo que ya vimos

- [Clase 1](../clase1.html#/alpine_distro): Alpine, la distribución chica que usan muchas imágenes.
- [Clase 2](../clase2.html#/tipos_hipervisor): los hipervisores, y ejemplos como Proxmox y KVM.
- [Clase 11](../clase11.html#/firmas_por_que_confiamos): por qué confiamos en un repositorio. Con las imágenes de contenedores pasa lo mismo.
- [Clase 17](../clase17.html#/nombres_de_las_interfaces): los nombres de interfaz como `eth0`, y los [puertos](../clase17.html#/puertos).

> **Nota docente:** hoy no hay red interna: cada laboratorio usa una sola VM. Lo de la clase 11 se retoma en «Imágenes de confianza y actualización». En la clase 14 vimos [`journalctl` por programa](../clase14.html#/por_programa_y_por_texto); en Docker los logs van por otro camino (`docker logs`, que se nombra en «Un servicio en una línea»).

---

<a id="que_es_un_contenedor"></a>

## Qué es un contenedor

---

<a id="contenedor"></a>

### «Contenedor»

Un programa necesita más que su código: bibliotecas, versiones, archivos de configuración. Si la máquina de producción tiene otras versiones, el programa falla.

Un contenedor empaqueta el programa con todo lo que necesita y lo ejecuta aislado del resto.

- El mismo contenedor corre igual en la notebook, en el servidor de pruebas y en producción.
- Dos programas que piden versiones distintas de la misma biblioteca conviven sin pisarse.

> Resuelve o intenta resolver el inconveniente de «En mi máquina funciona».

> **Nota docente:** quien administra servidores lo vive cuando la actualización de un paquete rompe otra aplicación del mismo equipo. La comparación con un departamento queda para la diapositiva siguiente.

---

<a id="una_vm_y_un_contenedor"></a>

### Una VM y un contenedor

![Dos pilas de capas lado a lado. A la izquierda, máquinas virtuales: hardware, sistema anfitrión, hipervisor VirtualBox y dos VM, cada una con aplicación, bibliotecas y su kernel propio. A la derecha, contenedores: hardware, anfitrión con kernel Linux, motor Docker o Podman y dos contenedores, cada uno con aplicación y bibliotecas y sin kernel propio](img/c20/vm-contenedor.svg)

La VM repite el kernel en cada máquina. El contenedor usa el del anfitrión.

> **Nota docente:** el dibujo reemplaza a la tabla comparativa, que no entra junto con el diagrama en una diapositiva. Si se quiere decir de palabra: la VM lleva un sistema completo con su kernel y la administra el [hipervisor](../clase2.html#/tipos_hipervisor); el contenedor lleva el programa y sus archivos, lo administra el motor de contenedores y el aislamiento es de procesos dentro del mismo kernel, mientras que el de la VM es de hardware virtual. La imagen de «departamento completo contra habitación con llave» también sirve. Con un anfitrión Windows o Mac, Docker Desktop corre una VM Linux por debajo: el kernel compartido es el de esa VM. Un contenedor Linux necesita kernel Linux. En el dibujo, el hipervisor es VirtualBox, como en el curso; el motor es Docker o Podman. El diagrama se muestra con dos VM y dos contenedores por claridad.

---

<a id="que_se_gana_y_que_se_pierde"></a>

### Qué se gana y qué se pierde

Se gana:

- Arranca en segundos: no hay que iniciar un sistema operativo.
- Ocupa poco: no trae kernel ni sistema completo.
- Se borra y se vuelve a crear idéntico.

Se pierde:

- Aislamiento: como el kernel es uno, una falla del kernel afecta a todos.
- Sistemas distintos: sin Windows en un anfitrión Linux, ni otro kernel.
- Comodidad: el contenedor se piensa descartable. Lo que importa se guarda afuera.

> **Nota docente:** no se midieron tiempos de arranque ni tamaños comparados, así que no van cifras. Si preguntan por seguridad: se retoma en la sección Seguridad.

---

<a id="un_contenedor_es_un_proceso"></a>

### Un contenedor es un proceso

Un contenedor es un proceso común del anfitrión (o un grupo de procesos), al que el kernel le recorta lo que puede ver y lo que puede usar.

- Lo que puede ver: lo decide un mecanismo del kernel, los namespaces. Para el contenedor es como tener un equipo aparte.
- Lo que puede usar: con otro mecanismo, los cgroups, se le puede limitar la CPU y la memoria.

El proceso tiene un nombre en la lista de procesos del anfitrión, como cualquier otro. Cuando ese proceso termina, el contenedor se detiene.

> **Nota docente:** esta diapositiva es el centro de la primera parte. Los dos mecanismos son del kernel de Linux y existen desde hace años; Docker y Podman los usan, no los inventaron. Namespaces y cgroups solo se nombran, sin detalle y sin demostración, como se acordó. Si preguntan por los cgroups: son la línea `CGroup` de [`systemctl status`](../clase10.html#/leer_systemctl_status) de la clase 10, y con `sudo docker run --memory 64m --cpus 0.5 ...` se limita un contenedor; probado, en el registro de datos y cgroups. La prueba de que es un proceso más del anfitrión está en la diapositiva «El contenedor visto desde el anfitrión».

---

<a id="consultas"></a>

### Consultas

Repaso de lo que vimos:

- Qué problema resuelve un contenedor
- Diferencias con una máquina virtual
- Un contenedor es un proceso del anfitrión

---

<a id="la_familia_de_contenedores"></a>

## La familia de contenedores

---

<a id="lxc_e_incus"></a>

### LXC e Incus

LXC (*Linux Containers*) existe desde antes que Docker y usa los mismos mecanismos del kernel.

Incus es un administrador que trabaja sobre LXC y permite manejar contenedores y también VM con una línea de comandos. Es la continuación comunitaria de LXD.

Un contenedor de LXC o Incus se parece a un Debian mínimo: tiene su `init`, se le instalan paquetes y se le asignan direcciones, como a cualquier otro equipo.

Hoy los nombramos y no los usamos.

> **Nota docente:** sin práctica. Si preguntan por la diferencia con Docker: a LXC se lo llama contenedor de sistema, porque arranca su propio `init` y varios servicios; Docker y Podman son de aplicación, un programa por contenedor que termina cuando termina el programa. Incus es una continuación comunitaria de LXD; el origen exacto es dato de contexto, sin comprobar en esta preparación.

---

<a id="los_ct_de_proxmox"></a>

### Los CT de Proxmox

[Proxmox](../clase2.html#/tipos_hipervisor) VE administra dos tipos de máquinas: las VM (con KVM) y los CT, que son contenedores LXC.

|  | VM | CT |
| --- | --- | --- |
| Kernel | propio | el del anfitrión |
| Sistema invitado | cualquiera, también Windows | solo Linux |
| Arranque y consumo | más pesado | más liviano |
| Aislamiento | fuerte | menor, comparte kernel |

- CT: servicios Linux livianos que se administran como una máquina más (DNS, un servidor web, una base de datos).
- VM: cuando hace falta otro sistema operativo, otro kernel o más aislamiento.

> **Nota docente:** Proxmox se nombró en la clase 2 como hipervisor. Los CT se crean desde una plantilla y se ven en la misma interfaz web que las VM. Criterio de elección propuesto; sin práctica y sin Proxmox para comprobar en esta preparación.

---

<a id="docker_podman_y_oci"></a>

### Docker, Podman y OCI

- [Docker](https://www.docker.com/) popularizó los contenedores en 2013. Es la herramienta más usada.
- [Podman](https://podman.io/) hace lo mismo con casi los mismos comandos, pero sin un servicio central y sin necesitar root. Lo desarrolla Red Hat y es el que viene con Rocky y la familia Red Hat.
- OCI (*Open Container Initiative*) define el formato de las imágenes y cómo se ejecuta un contenedor.

Por la OCI, una imagen sirve en Docker y en Podman.

> **Nota docente:** la OCI la sostiene la Linux Foundation. La imagen que se baja con Docker se usa igual con Podman; así se hace en los laboratorios. Fechas y organizaciones de esta diapositiva son de conocimiento general, sin verificar contra una fuente en esta preparación. También existen `containerd` y `runc`, que son los componentes que Docker usa por dentro y que Podman reemplaza con `crun`; en la prueba, Podman en Rocky usó `crun` 1.27.

---

<a id="cuando_los_contenedores_son_muchos"></a>

### Escalabilidad de contenedores

Un solo equipo se maneja con Docker o Podman. Cuando hay muchos equipos y muchos contenedores, hace falta un orquestador, que decide dónde corre cada uno, los reinicia y los reparte.

- Kubernetes es el orquestador más usado.
- Docker Swarm viene con Docker y es más sencillo.

Hoy solo los nombramos. Nos quedamos con uno o dos contenedores en un equipo.

> **Nota docente:** sin práctica. Si preguntan por Kubernetes: es un curso entero.

---

<a id="consultas_2"></a>

### Consultas

Repaso de lo que vimos:

- LXC e Incus
- CT y VM en Proxmox
- Docker, Podman y la OCI
- Orquestadores: solo nombrados

---

<a id="imagenes_y_contenedores"></a>

## Imágenes y contenedores

---

<a id="imagen_y_contenedor"></a>

### Imagen y contenedor

Una imagen es una plantilla: el programa y los archivos que necesita, armados de antemano. No se ejecuta ni se modifica.

Un contenedor es una instancia de esa imagen en marcha.

Es la relación entre una receta y los platos que se cocinan con ella. Una receta sirve para muchos platos, y borrar un plato no borra la receta.

- Con una imagen se pueden crear muchos contenedores.
- Si borramos el contenedor, la imagen queda.

> **Nota docente:** el término en inglés es *image*; no confundir con una imagen de disco (ISO) ni con una imagen de VM (OVA). Si ayuda: la OVA de Rocky del curso es algo parecido a una imagen, de una VM.

---

<a id="capas_y_capa_escribible"></a>

### Capas y capa escribible

![Una imagen httpd 2.4 como pila de cuatro capas de solo lectura: Debian trixie-slim, bibliotecas y certificados, Apache 2.4.71 compilado y el script de arranque. Arriba, dos contenedores, web1 y web2, comparten esa imagen y cada uno tiene su propia capa escribible](img/c20/capas-imagen.svg)

- Una imagen se arma en capas que se descargan por separado y solo se leen.
- Al crear el contenedor, Docker agrega arriba una capa donde escribe.
- Al borrar el contenedor, esa capa desaparece.

> **Nota docente:** las capas del dibujo salen de `docker history httpd:2.4` (en `validacion/httpd-capas-2026-11-15.txt`). La base es Debian trixie-slim: la capa de abajo de `httpd:2.4` es idéntica, por su huella, a la única capa de `debian:trixie-slim`. `docker history` muestra más líneas que capas con contenido: las de tamaño 0 B (`ENV`, `CMD`, `EXPOSE`, `STOPSIGNAL`) son solo metadatos. El dibujo agrupa en cuatro: Debian (87,7 MB), bibliotecas y certificados (7 MB, sumada una capa de 16,4 kB que crea la carpeta de Apache), Apache 2.4.71 compilado (35,1 MB, con una capa de 4,1 kB del directorio de trabajo) y el script `httpd-foreground` (20,5 kB). Los tamaños son los de la imagen de hoy y cambian con cada versión. Es el motivo de que los datos importantes no se guarden en el contenedor, tema de la sección Docker. Se sacó el `docker pull` con las líneas de capas: con el dibujo alcanza.

---

<a id="registros_y_nombre_de_una_imagen"></a>

### Registros y nombre de una imagen

Las imágenes se bajan de un registro: un servidor que las guarda. El más usado es Docker Hub (`docker.io`). Otros son `quay.io` y `ghcr.io`.

El nombre completo tiene partes:

```text
docker.io/library/httpd:2.4
```

| Parte | En el ejemplo | Qué es |
| --- | --- | --- |
| Registro | `docker.io` | dónde está |
| Usuario o grupo | `library` | quién la publica; `library` son las oficiales |
| Imagen | `httpd` | el programa |
| Etiqueta | `2.4` | la versión |

Docker completa lo que falta: `httpd:2.4` es `docker.io/library/httpd:2.4`. Si no hay etiqueta, usa `latest`.

> **Nota docente:** conviene escribir siempre la etiqueta. `latest` es solo un nombre y puede cambiar de versión cuando se publica una nueva. En la prueba la etiqueta `2.4` bajó Apache 2.4.71. Podman no completa el registro por su cuenta; se ve en su sección.

---

<a id="ciclo_de_vida_de_un_contenedor"></a>

### Ciclo de vida de un contenedor

![Cuatro estados en fila: imagen, corriendo, detenido y borrado. Docker run lleva de imagen a corriendo, docker stop de corriendo a detenido, docker start de detenido a corriendo y docker rm de detenido a borrado. Una flecha de corriendo a detenido indica que el programa termina, como hello-world. Al borrar el contenedor la imagen queda](img/c20/ciclo-vida.svg)

Un contenedor detenido sigue existiendo y se ve con `docker ps -a`.

> **Nota docente:** el dibujo reemplaza el diagrama de texto y la tabla de comandos. `docker run` crea el contenedor a partir de una imagen y lo arranca; `docker stop` lo detiene; `docker start` lo arranca otra vez, con lo que había en su capa; `docker rm` lo borra, con su capa. `docker ps` solo lista los que están corriendo. Si el programa principal del contenedor termina, el contenedor queda `Exited`; se ve en la prueba de `hello-world`, que imprime el mensaje y termina.

---

<a id="consultas_3"></a>

### Consultas

Repaso de lo que vimos:

- Imagen y contenedor
- Capas y capa escribible
- Registro, nombre y etiqueta
- Crear, detener, arrancar y borrar

---

<a id="docker"></a>

## Docker

---

<a id="como_esta_armado_docker"></a>

### Cómo está armado Docker

Docker tiene dos partes:

- Un servicio, `dockerd`, que corre como root, guarda las imágenes y crea los contenedores.
- Un cliente, el comando `docker`, que le pide cosas al servicio por un socket: `/var/run/docker.sock`.

```text
$ ls -l /var/run/docker.sock
srw-rw---- 1 root docker 0 Nov 13 09:04 /var/run/docker.sock
```

El servicio lo administra systemd, como cualquier otro: `systemctl status docker`, como en la [clase 10](../clase10.html#/leer_systemctl_status).

El socket pertenece a root y al grupo `docker`. Quien está en ese grupo puede dar órdenes al servicio.

> **Nota docente:** el socket es el que importa en la sección de Seguridad. Debajo de `dockerd` trabajan `containerd` y `runc`, que no hace falta explicar. En el equipo de prueba, `docker.service` figura dentro de `system.slice`. El cliente puede hablar con un servicio remoto; no se muestra.

---

<a id="instalar_docker_en_debian"></a>

### Instalar Docker en Debian

Usamos los paquetes de Debian: se instalan con `apt`, como cualquier otro, y se actualizan con el sistema.

```text
sudo apt install docker.io docker-compose
```

En Debian 13 son Docker 26.1.5 y Compose 2.26.1. La instalación y la comprobación las hacemos en el laboratorio.

Para usarlo vamos a escribir `sudo docker`, porque el usuario del curso no está en el grupo `docker`. Por qué no lo agregamos al grupo, lo vemos en Seguridad.

> **Nota docente:** esta diapositiva junta la instalación y la comprobación, que eran dos; el detalle va al laboratorio. `docker.io` trae el servicio, el cliente y lo que necesitan; `docker-compose` agrega el comando `docker compose`. Para comprobar: `systemctl status docker`, `docker --version` (dio `Docker version 26.1.5+dfsg1, build a72d7cd`), `docker compose version` (dio `Docker Compose version 2.26.1-4`) y `sudo docker ps`. Ver la versión no necesita hablar con el servicio; sin `sudo`, `docker ps` falla con «permission denied» al abrir el socket. En la VM Debian del Laboratorio 19.1 el paquete dejó el servicio activo y habilitado, y `docker ps` sin `sudo` dio ese error (validación). Decisión del docente: se instala el paquete de Debian en el laboratorio. Probado: `apt-get install -y docker.io docker-compose` en un contenedor `debian:13` (`--privileged`), con `dockerd` lanzado a mano porque no hay systemd; dejó `docker.io 26.1.5+dfsg1-9+deb13u1`, `docker-compose 2.26.1-4`, `containerd 1.7.24` y `runc 1.1.15`, y `docker run hello-world` funcionó (registro). El `apt install` con `sudo` no se probó así: ahí se corrió como root, sin `sudo`. El `dockerd` anidado eligió solo el motor de almacenamiento `vfs`; en una VM va a usar `overlay2` (no se probó). Con el paquete de Debian la versión se queda en la 26 y recibe solo correcciones; el repositorio oficial de Docker da la versión más nueva y se explica en su [guía de instalación en Debian](https://docs.docker.com/engine/install/debian/), con repositorio y clave de terceros. No se instaló ni se probó. El resto de las salidas de esta sección son de Docker 29.4.3 de este equipo; los comandos son los mismos.

---

<a id="un_primer_contenedor"></a>

### Un primer contenedor

```text
$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

- No tenía la imagen: la bajó de Docker Hub.
- Creó el contenedor, imprimió el mensaje y terminó.

Nos dice que Docker funciona y que llega a Internet.

> **Nota docente:** salida recortada: se sacaron las líneas de `Digest` y el texto que explica los pasos de Docker. El mensaje completo está en el registro de la prueba. La imagen pesa pocos kilobytes (25,9 kB en el listado de la prueba): es un solo programa. Con `docker ps -a` se ve el contenedor `Exited`.

---

<a id="un_servicio_en_una_linea"></a>

### Un servicio en una línea

Un servidor web Apache, andando, con una sola línea:

```text
sudo docker run -d --name web -p 8080:80 httpd:2.4
```

```text
$ curl -s http://localhost:8080
<title>It works! Apache httpd</title>
<p>It works!</p>
```

No instalamos Apache ni tocamos su configuración. Docker bajó la imagen, creó el contenedor y lo dejó corriendo en el puerto 8080.

Lo que escribe Apache se ve con `sudo docker logs web`. El paso a paso lo hacemos en el laboratorio.

> **Nota docente:** es la idea que tiene que quedar: un servicio completo con una línea. Las opciones se nombran de palabra, sin detenerse: `-d` en segundo plano, `--name web` un nombre propio, `-p 8080:80` el puerto (se explica en la diapositiva siguiente) y `httpd:2.4` la imagen oficial de Apache. Con `sudo docker ps` se ve corriendo; en la prueba: `1e67d427afb9   httpd:2.4   Up 2 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   web` (sin las columnas `COMMAND` y `CREATED`). La salida de `curl` está recortada: la página real tiene nueve líneas, y se dejaron solo el título y el párrafo. `docker logs web` mostró, entre otras, la línea del pedido de `curl`: `172.17.0.1 - - [14/Nov/2026:01:02:32 +0000] "GET / HTTP/1.1" 200 191`; `172.17.0.1` es el anfitrión visto desde la red de Docker. Docker guarda por defecto la salida de cada contenedor en sus propios archivos y no en el journal (comparar con `journalctl -u`, [clase 14](../clase14.html#/por_programa_y_por_texto)); el driver de logs del paquete de Debian no se comprobó (`sudo docker info --format '{{.LoggingDriver}}'` en la VM). `docker logs -f web` sigue el log, como `tail -f`. La imagen se bajó en este primer `run`, así que la primera vez tarda más que las siguientes.

---

<a id="que_significa_publicar_un_puerto"></a>

### Qué significa publicar un puerto

Dentro del contenedor, Apache escucha en el puerto 80 de su propia red. Desde afuera no se ve.

Publicar es decir: lo que llegue al puerto 8080 del anfitrión, va al puerto 80 del contenedor.

```text
-p 8080:80
   │    └─ puerto del contenedor
   └────── puerto del anfitrión
```

Va primero el del anfitrión. Si el 8080 ya está ocupado, Docker no arranca el contenedor: se elige otro puerto.

`sudo docker ps` lo muestra como `0.0.0.0:8080->80/tcp`: escucha en todas las direcciones del equipo, como vimos en los [puertos de la clase 17](../clase17.html#/puertos).

> **Nota docente:** el orden `anfitrión:contenedor` es la confusión habitual. Docker publica en `0.0.0.0` y en IPv6 (`[::]`), como se ve en la prueba. Para limitarlo a la propia máquina: `-p 127.0.0.1:8080:80`, que es la sintaxis de la documentación y no se probó acá; se relaciona con [escuchar solo donde hace falta](../clase17.html#/escuchar_solo_donde_hace_falta). El mensaje de puerto ocupado no se probó. En el laboratorio, `8080` en la VM y un reenvío de VirtualBox para abrirlo desde el navegador del anfitrión.

---

<a id="el_contenedor_visto_desde_el_anfitrion"></a>

### El contenedor visto desde el anfitrión

Desde el anfitrión, Apache es un proceso más:

```text
ps -o pid,user,cmd -C httpd
    PID USER     CMD
  41063 root     httpd -DFOREGROUND
  41138 www-data httpd -DFOREGROUND
  41139 www-data httpd -DFOREGROUND
  41140 www-data httpd -DFOREGROUND
```

El comando `ps` lo ve como cualquier otro programa. Los procesos del contenedor son procesos del anfitrión.

> **Nota docente:** `ps` salió sin `sudo` y mostró los procesos del contenedor porque el kernel es uno. Los números de PID cambian en cada prueba. `docker top web` muestra lo mismo con el `PPID`. En el registro de la prueba, dentro del contenedor el primer proceso de Apache figura como PID 1 (en el log de Apache: `[pid 1:tid 1]`), y desde el anfitrión es el 41063: mismo proceso, dos números. Dentro del contenedor, `cat /etc/hostname` dio `1e67d427afb9`, que es el ID del contenedor que se ve en `docker ps`. La imagen de `httpd` no trae el comando `ip`.

---

<a id="que_pasa_con_los_datos"></a>

### ¿Qué pasa con los datos?

Si no hacemos nada, lo que el contenedor escribe queda en su capa escribible. Mientras el contenedor exista, los datos siguen. Si se borra, se pierden.

`exec` ejecuta un comando dentro del contenedor en marcha:

```text
$ sudo docker exec web sh -c \
    'echo "<h1>Hola</h1>" > /usr/local/apache2/htdocs/index.html'
$ curl -s http://localhost:8080
<h1>Hola</h1>
```

| Qué hacemos | ¿Se pierde la página? |
| --- | --- |
| Detener y arrancar (`stop`, `start`) | no: sigue «Hola» |
| Reiniciar el equipo | no, si el contenedor no se borra |
| Borrar el contenedor (`rm`) y crearlo de nuevo | sí: vuelve «It works!» |
| Recrearlo para usar una imagen nueva | sí, por lo mismo |

> **Nota docente:** prueba real en `validacion/docker-datos-capa-2026-11-15.txt`: con `httpd:2.4`, después de `stop` y `start` y de `docker restart`, `curl` siguió dando `<h1>Hola</h1>`; con `docker rm -f` y un `run` nuevo volvió `It works!`. «Reiniciar el equipo» no se probó: es lo que se espera, porque el reinicio detiene y arranca los contenedores sin borrarlos, pero hay que comprobarlo en la VM. La última fila es la misma del `rm`: actualizar la imagen implica borrar y recrear. Salida de `curl` de `It works!` recortada, como en «Un servicio en una línea». Es el motivo de la diapositiva siguiente: lo que importa se guarda afuera.

---

<a id="guardar_los_datos_afuera"></a>

### Guardar los datos afuera

Para que los datos sobrevivan al contenedor, se guardan fuera de su capa. Hay dos formas:

- Montaje de un directorio del anfitrión (*bind mount*): una carpeta del anfitrión aparece dentro del contenedor. Los archivos están en el anfitrión y se editan desde ahí.
- Volumen con nombre (*named volume*): un espacio que administra Docker, en `/var/lib/docker/volumes/`.

Al borrar el contenedor, las dos quedan. El contenedor nuevo vuelve a montarlas y encuentra todo.

> **Nota docente:** esta diapositiva no muestra comandos ni sintaxis, por decisión del docente; tampoco se practica en el laboratorio, que queda corto. La sintaxis es `-v origen:destino`. Pruebas del 13 de noviembre, en datos y cgroups y en volumen: con un directorio montado, un cambio en el archivo se veía al instante, y después de `stop`, `rm` y un `run` nuevo con el mismo montaje la página seguía. `docker inspect` mostró el montaje como `Type: bind`. Con un volumen, otro contenedor leyó el archivo que escribió el primero; desde un usuario común, `ls /var/lib/docker/volumes` dio `Permission denied`. Así se actualiza un servicio: se baja la imagen nueva, se borra el contenedor y se vuelve a crear con el mismo montaje; la actualización con `pull` no se probó. Si preguntan por Rocky: con SELinux activo, el montaje de un directorio con Podman lleva `:Z` al final (`man podman-run`); no se probó.

---

<a id="docker_compose"></a>

### Docker Compose

Escribir el `docker run` completo cada vez es incómodo. Compose lo describe en un archivo, `compose.yaml`, y levanta todo con un comando:

```text
services:
  web:
    image: httpd:2.4
    ports:
      - "8080:80"
    restart: unless-stopped
```

```text
sudo docker compose up -d
sudo docker compose ps
sudo docker compose down
```

`restart: unless-stopped` hace que el contenedor vuelva a arrancar con el equipo.

> **Nota docente:** un solo servicio, que es el alcance acordado; los compose con varios servicios quedan para el curso de Docker. Se ejecuta desde la carpeta del `compose.yaml`; el nombre del proyecto es el de la carpeta (`miweb-web-1` en la prueba). `down` borra el contenedor y la red que creó. El ejemplo del archivo no monta ningún directorio, para no mostrar la sintaxis; en la prueba llevaba además un `volumes:` con `./sitio` y el directorio seguía después del `down`. `compose.yaml` es el nombre actual; `docker-compose.yml` también se reconoce. `restart: unless-stopped` se escribió, pero no se probó con un reinicio del equipo.

---

<a id="consultas_4"></a>

### Consultas

Repaso de lo que vimos:

- Cómo está armado Docker y cómo se instala en Debian
- `run`, `ps`, `logs`, `exec`, `stop` y `rm`
- Publicar un puerto con `-p`
- Qué pasa con los datos y cómo guardarlos afuera
- Compose con un servicio

---

<a id="podman"></a>

## Podman

---

<a id="sin_servicio_central_y_sin_root"></a>

### Sin servicio central y sin root

Podman tiene los mismos comandos que Docker, con dos diferencias de fondo:

- No hay un servicio central. Cada contenedor lo supervisa un programa chico, `conmon`.
- Un usuario común puede crear contenedores sin ser root (*rootless*). Los procesos del contenedor son del usuario, no de root.

Sin root no se pueden usar los puertos menores de 1024. Por eso publicamos el 8080 y no el 80.

```text
ps -e -o pid,ppid,user,cmd --forest
  249     1 root  /usr/bin/conmon --api-version 1 -c 553d8a50687c...
  251   249 root   \_ httpd -DFOREGROUND
  255   251 33         \_ httpd -DFOREGROUND
```

En Rocky 9 Podman viene en los repositorios: `sudo dnf install podman`.

> **Nota docente:** la salida es de un contenedor Rocky 9.8 con Podman 5.8.2 corriendo como root, y está recortada: sin `fuse-overlayfs` ni la línea de `ps`, con un solo hijo de `httpd` y la línea de `conmon` acortada. No hay `podman.service`; en el equipo de prueba `conmon` es el padre de `httpd`. El modo rootless no se pudo probar dentro de un contenedor (falló `newuidmap` por el entorno anidado). En la VM Rocky del Laboratorio 19.2 sí: Podman 5.8.2, los procesos `httpd` figuran como del usuario y, los hijos, con el UID 100032, y `-p 80:80` sin root falló con `Failed to bind port 80 (Permission denied)` (validación). En Debian 13 también está: `podman` 5.4.2 en `apt-cache policy`.

---

<a id="los_mismos_comandos"></a>

### Los mismos comandos

Los mismos ejemplos de Docker, con `podman` en lugar de `docker`:

```text
$ podman run -d --name web -p 8080:80 docker.io/library/httpd:2.4
$ podman ps
CONTAINER ID  IMAGE                        STATUS        PORTS                 NAMES
d6770d56ddb5  docker.io/library/httpd:2.4  Up 2 seconds  0.0.0.0:8080->80/tcp  web
$ curl -s http://localhost:8080 | grep -E 'title|<p>'
<title>It works! Apache httpd</title>
<p>It works!</p>
$ podman logs web
10.88.0.1 - - [15/Nov/2026:21:53:04 +0000] "GET / HTTP/1.1" 200 191
$ podman stop web
$ podman rm web
```

Con Podman escribimos el nombre completo de la imagen, con el registro.

> **Nota docente:** salida de la prueba en Rocky 9.8 (registro), sin `sudo` porque el contenedor corre como root. `podman ps` recortado: sin las columnas `COMMAND` y `CREATED`. `podman logs web` se recortó a la última de las dos líneas que se pidieron (`tail -2`) y no es el log completo. En una VM con rootless, el usuario no usa `sudo`. La imagen es la misma de Docker Hub, porque ambos siguen la OCI. Si alguien pregunta por qué con Docker alcanza `httpd:2.4`: Docker completa el registro por su cuenta y Podman, por defecto, no (con `podman pull httpd` en el contenedor Rocky de la prueba, sin terminal, falló con «short-name resolution enforced»; con una terminal, Podman pregunta de qué registro). En la VM Rocky del laboratorio el nombre corto anduvo porque la imagen ya estaba bajada, y `hello-world` tiene un alias a `quay.io/podman/hello`: con el nombre completo se evita la sorpresa. El detalle está en el registro del 13 y no va en diapositivas.

---

<a id="docker_y_podman"></a>

### Docker y Podman

|  | Docker | Podman |
| --- | --- | --- |
| Servicio central | `dockerd`, como root | ninguno |
| Usuario común | con el grupo `docker`, que da acceso de root | rootless |
| Comando | `docker` | `podman`, casi igual |
| Imágenes | del formato OCI | del formato OCI |
| Compose | `docker compose` | `podman-compose`, en Rocky desde EPEL |

Se pueden usar los dos. Docker es lo más común en tutoriales y en equipos de desarrollo; Podman, en la familia Red Hat.

> **Nota docente:** cada fila sale de lo probado, salvo la de Compose (`podman-compose` no se ejecutó). Rootless se comprobó en la VM Rocky del Laboratorio 19.2. Sin la configuración de EPEL, `dnf info` en Rocky no encuentra `podman-compose`; con `epel-release` aparece la versión 1.5.0 en `epel`. En Debian 13 `podman-compose` 1.3.0 está en el repositorio principal. Docker también tiene un modo rootless; no se mostró. «Casi igual» porque algunas opciones difieren. Una VM puede tener los dos instalados, pero en el laboratorio se separan para que cada uno sea independiente.

---

<a id="consultas_5"></a>

### Consultas

Repaso de lo que vimos:

- Podman sin servicio central y rootless
- Los mismos comandos que Docker

---

<a id="seguridad"></a>

## Seguridad

---

<a id="el_grupo_docker"></a>

### El grupo docker

Quien puede hablar con el socket de Docker puede pedirle que monte cualquier carpeta del anfitrión dentro de un contenedor. Y `dockerd` corre como root.

Me pasó: me olvidé la contraseña de `sudo`. Entraba por SSH con clave y estaba en el grupo `docker`, así que la restablecí con un contenedor:

```text
$ docker run --rm -it -v /:/host debian:13 chroot /host passwd <usuario>
New password:
Retype new password:
passwd: password updated successfully
```

`-v /:/host` monta todo el sistema del anfitrión en `/host`, y `chroot /host` trabaja ahí como root. Estar en el grupo `docker` equivale a ser root.

- No sumes usuarios a ese grupo sin pensarlo.
- Con `sudo`, cada uso es una decisión explícita de quien lo escribe.
- Podman rootless evita el problema: el contenedor no tiene más permisos que el usuario.

> **Nota docente:** la anécdota es el caso real del docente, en primera persona; ajustarla a gusto. Prueba segura en un contenedor `debian:13` con `dockerd` propio (registro): se creó un usuario `ana` en el grupo `docker`, sin `sudo`; como `ana`, `cat /etc/shadow` dio `Permission denied` y el `docker run` de la diapositiva con `passwd ana` cambió su contraseña (el hash de `/etc/shadow` cambió). `passwd` pide una terminal: en la prueba se la dio `script -qc` con pausas entre los dos pedidos de contraseña. Sin terminal, `echo 'ana:nueva' | docker run --rm -i -v /:/host debian:13 chroot /host chpasswd` también funcionó, y la contraseña nueva coincide con el hash (comprobado con `crypt` de Perl). La salida de `passwd` se copió del registro; el comando de la diapositiva lleva `<usuario>` en lugar de `ana`. Otra forma de verlo, del 13 de noviembre (registro): con `docker run --rm -v /etc/shadow:/s:ro debian:13 cut -d: -f1 /s` un usuario común del grupo leyó los nombres de `/etc/shadow`, que él no puede leer con `cat`. El socket es `srw-rw---- 1 root docker`. Root dentro del contenedor es el mismo root del anfitrión, aunque Docker le quita algunas capacidades, salvo que se configure otra cosa. Podman rootless se comprobó en la VM Rocky: los procesos del contenedor son del usuario. Esta prueba no se hizo en el equipo del docente ni en una VM: nunca se cambió ninguna contraseña real.

---

<a id="imagenes_de_confianza_y_actualizacion"></a>

### Imágenes de confianza y actualización

Una imagen es software de otro. Cuando la bajamos y la ejecutamos, confiamos en quien la armó, igual que con un [repositorio de terceros](../clase11.html#/firmas_por_que_confiamos).

- Preferir las imágenes oficiales (`library/` en Docker Hub) o de un editor conocido.
- Fijar la versión con la etiqueta (`httpd:2.4`) y no usar `latest`.
- Un contenedor no se actualiza solo: hay que bajar la imagen nueva, borrar el contenedor y crearlo de nuevo.

Un contenedor con una versión vieja puede tener fallas conocidas aunque el anfitrión esté al día.

> **Nota docente:** el procedimiento de actualización (`pull`, `stop`, `rm`, `run`) se explica con lo ya visto; no se probó con una versión vieja. Un detalle: el anfitrión se actualiza con `apt upgrade`, pero eso no toca lo que hay dentro de las imágenes.

---

<a id="puertos_publicados_y_firewall"></a>

### Puertos publicados y firewall

Cuando publicamos un puerto con `-p`, Docker lo abre en todas las direcciones del equipo: `0.0.0.0:8080`, como vimos al publicar el puerto.

A tener en cuenta:

- Publicar solo lo que hace falta.
- Si el puerto es solo para el propio equipo, publicarlo en `127.0.0.1`.

---

<a id="consultas_6"></a>

### Consultas

Repaso de lo que vimos:

- Estar en el grupo `docker` equivale a ser root
- Imágenes oficiales y con versión fija
- Actualizar un contenedor significa recrearlo
- Publicar solo los puertos que hacen falta

---

<a id="cierre"></a>

## Cierre

---

<a id="queres_saber_mas_de_docker"></a>

### ¿Querés saber más de Docker?

Hoy vimos lo justo para levantar un servicio y saber dónde quedan sus datos. Para el resto hay un curso entero que armamos con el IDEP, y casualmente lo doy yo XD.

El año que viene se vuelve a dictar, cualquier cosa me escriben.

Lo que queda para ese curso:

- `Dockerfile` y `docker build`: armar imágenes propias
- Redes definidas por el usuario
- Compose con varios servicios
- Registros privados
- Montajes y persistencia
- ¡Y mucho más!

---

<a id="resumen"></a>

### Resumen

- Un contenedor es un proceso del anfitrión, con su propia vista de los recursos, y se le pueden limitar la CPU y la memoria. No lleva kernel.
- Una imagen es la plantilla; el contenedor es la instancia. El contenedor se borra, los datos van afuera: en un directorio del anfitrión o en un volumen.
- LXC, Incus y los CT de Proxmox se manejan como una VM liviana. Docker y Podman corren un programa por contenedor y usan las mismas imágenes, gracias a la OCI.
- Docker: `run -d --name -p`, `ps`, `logs`, `exec`, `stop`, `rm` y `compose.yaml`.
- Podman: los mismos comandos, sin servicio central, rootless, con el nombre completo de la imagen.
- El grupo `docker` equivale a root. Imágenes oficiales con versión fija, y puertos publicados solo si hacen falta.

---

<a id="labs"></a>

## Actividades prácticas y laboratorios

---

<a id="labs_clase"></a>

### Actividad práctica: Laboratorios 19.1 y 19.2

Los dos laboratorios hacen lo mismo, con otra herramienta:

- Instalar Docker o Podman y probarlo con `hello-world`.
- Levantar Apache con una línea, en el puerto 8080.
- Probarlo con `curl` y desde el navegador del anfitrión, con un reenvío de puertos de VirtualBox.
- Dejarlo instalado, sin que arranque solo.

[Laboratorio 19.1: Contenedores con Docker en Debian](https://github.com/kity-linuxero/linux410-labs/blob/main/lab19/lab19.1.md)

[Laboratorio 19.2: Contenedores con Podman en Rocky Linux](https://github.com/kity-linuxero/linux410-labs/blob/main/lab19/lab19.2.md)

> **Nota docente:** los dos enlaces son previstos, no publicados. Laboratorio 19.1: Docker en la VM Debian, reenvío del 8080. Laboratorio 19.2: Podman en la Rocky de la OVA, reenvío del 8081 al 8080 y el 8080 abierto en firewalld hasta el próximo reinicio. Sin red entre las VM y sin depender de laboratorios anteriores: solo Debian con SSH (Laboratorio 3) y la OVA de Rocky. Al final, Docker queda instalado con `docker.service`, `docker.socket` y `containerd.service` deshabilitados (Docker arranca `containerd` al iniciar: lo comprobó la validación); Podman no tiene servicio que deshabilitar.

---

<a id="referencias"></a>

### Referencias

- Ayuda local: `man docker-run`, `man podman-run`, `man podman`.
- Docker: [documentación de Compose](https://docs.docker.com/compose/).
- Podman: [documentación oficial](https://docs.podman.io/).
- OCI: [Open Container Initiative](https://opencontainers.org/).
- Incus: [sitio del proyecto](https://linuxcontainers.org/incus/) y Proxmox: [contenedores LXC](https://pve.proxmox.com/wiki/Linux_Container).

> **Nota docente:** los cinco enlaces respondieron el 2026-11-15. Los nombres de los manuales `man docker-run` y `man podman-run` dependen de que el paquete los instale.

---

<a id="fin"></a>


