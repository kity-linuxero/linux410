<a id="inicio"></a>

# Administración de servidores GNU/Linux

## Clase 21: Compartir recursos por la red

Módulo 2: Administración de Servidores

---

<a id="index"></a>

### Temas de la clase 21

- [Compartir archivos en red](#compartir_archivos_en_red)
- [NFS](#nfs)
- [Samba](#samba)
- [Otras formas de compartir: SSHFS e iSCSI](#otras_formas_de_compartir)
- [Permisos](#permisos)
- [Actividades prácticas y laboratorios](#labs)

[Exportar a PDF](../clase21.html?print-pdf)

---

<a id="objetivos_de_la_clase"></a>

### Objetivos de la clase

Al finalizar vas a poder:

- Explicar qué es un recurso compartido en red y cuándo conviene NFS, Samba o SSHFS.
- Publicar un directorio con NFS y montarlo desde otro equipo.
- Publicar un directorio con Samba y acceder desde Linux.
- Montar un directorio remoto por SSH, sin instalar un servidor nuevo.
- Entender quién queda como dueño de los archivos y por qué pueden fallar los permisos.

---

<a id="lo_que_ya_vimos"></a>

### Lo que ya vimos

- [Clase 8](../clase8.html#/numeros_y_nombres): el sistema trabaja con números de UID y los nombres son una traducción. Hoy importa en las dos puntas.
- [Clase 9](../clase9.html#/permisos_en_un_directorio): los permisos de un directorio. Siguen valiendo en el servidor.
- [Clase 10](../clase10.html#/administrar_un_servicio): administrar un servicio con `systemctl`.
- [Clase 12](../clase12.html#/mount_y_umount): `mount` y `umount`, y el [archivo `/etc/fstab`](../clase12.html#/etc_fstab) para montar al arrancar.
- [Clase 17](../clase17.html#/la_red_del_laboratorio): la red interna entre las dos VM, y los [puertos](../clase17.html#/puertos).
- [Clase 18](../clase18.html#/copiar_la_clave_al_servidor): las claves SSH, y [SFTP desde el explorador de archivos](../clase18.html#/sftp_desde_el_explorador_de_archivos).

> **Nota docente:** todas las anclas se comprobaron con grep contra los `id` de las secciones de `linux410/clase8.html`, `clase9.html`, `clase10.html`, `clase12.html`, `clase17.html` y `clase18.html`. Los dos laboratorios arman la red interna a mano, como el Laboratorio 18: Debian es `192.168.50.10` y Rocky `192.168.50.20`, con los nombres `debian` y `rocky` en `/etc/hosts`, que agrega cada laboratorio. Hoy cada tema nuevo arranca con la idea y después van los comandos; lo ya visto se nombra y se enlaza.

---

<a id="compartir_archivos_en_red"></a>

## Compartir archivos en red

---

<a id="un_directorio_que_esta_en_otro_equipo"></a>

### Un directorio que está en otro equipo

Hasta ahora, cada VM trabajó con sus propios discos. Compartir en red permite que un directorio de un equipo aparezca en otro, como si fuera una carpeta local.

Es como la carpeta de red de una oficina: los archivos están en un solo lugar y cada persona los abre desde su escritorio. El programa que los abre no se entera de que viajan por la red.

Se usa para:

- Tener los mismos archivos desde varios equipos.
- Guardar datos en un servidor y no en cada máquina.
- Dejar un directorio de documentos para un grupo.

> **Nota docente:** la idea ya la tienen del [montaje de la clase 12](../clase12.html#/mount_y_umount): una carpeta de la que cuelga otro sistema de archivos. Acá lo que cuelga está en otro equipo.

---

<a id="servidor_recurso_compartido_y_cliente"></a>

### Servidor, recurso compartido y cliente

- El servidor es el equipo que tiene los archivos y los ofrece.
- El recurso compartido (*share*, o exportación en NFS) es el directorio concreto que se ofrece.
- El cliente es el equipo que lo monta y lo usa.

En el curso:

```text
debian (192.168.50.10)  --- red interna --->  rocky (192.168.50.20)
servidor: ofrece el directorio                cliente: lo monta en /mnt
```

Al revés, solo en SSHFS: Rocky ofrece su directorio y Debian lo monta.

> **Nota docente:** NFS y Samba en Debian como servidor, Rocky como cliente (acordado). La red interna es la del Laboratorio 17; ahí `rocky` y `debian` ya se resuelven por `/etc/hosts`.

---

<a id="nfs_y_smb"></a>

### NFS y SMB

Hay dos protocolos muy usados para compartir archivos:

|  | NFS | SMB (Samba) |
| --- | --- | --- |
| Origen | mundo Unix | mundo Windows |
| En Linux | `nfs-kernel-server` | `samba` |
| Quién lo usa | Linux con Linux | Windows y Linux |
| Puerto | 2049 | 445 |

Samba es el programa de Linux que habla SMB.

Un cliente Windows entra a un recurso de Samba con `\\servidor\recurso`, sin instalar nada. En el curso lo probamos desde Linux.

> **Nota docente:** SMB nació en IBM y Microsoft lo convirtió en el protocolo de archivos de Windows; Samba es la implementación libre para Linux y Unix. Windows no se prueba en la práctica, por decisión del docente: alcanza con la línea de arriba, que es la sintaxis conocida de las rutas de red de Windows y no se probó acá. Con Samba se puede además hacer de servidor de dominio, que queda fuera de la clase.

---

<a id="nfs"></a>

## NFS

---

<a id="como_trabaja_nfs"></a>

### Cómo trabaja NFS

NFS (*Network File System*) hace que el cliente monte un directorio del servidor con el mismo `mount` de siempre. En el servidor, un servicio del kernel atiende los pedidos.

La versión 4 usa un solo puerto, el TCP 2049:

```text
$ sudo ss -tlnp | grep 2049
LISTEN 0      4096         0.0.0.0:2049       0.0.0.0:*
LISTEN 0      4096            [::]:2049          [::]:*
```

La versión 3 necesitaba además `rpcbind` (puerto 111) y `mountd`, que elegía puertos al azar. Con la 4 eso desaparece.

> **Nota docente:** la salida del `ss` está recortada: en el registro la línea de cada puerto lleva además los datos del proceso. El Debian de la prueba quedó con las versiones 3, 4, 4.1 y 4.2 habilitadas (`sudo cat /proc/fs/nfsd/versions` dio `+3 +4 +4.1 +4.2`), por eso en el registro también aparecen `rpcbind` en el 111 y `rpc.mountd` y `rpc.statd` en puertos altos. Para un cliente que habla v4 alcanza con el 2049. El cliente Rocky negoció la 4.2.

---

<a id="instalar_el_servidor"></a>

### Instalar el servidor

En Debian:

```text
sudo apt install nfs-kernel-server
```

El servicio se llama `nfs-server` y queda activo y habilitado:

```text
$ systemctl status nfs-server --no-pager
     Loaded: loaded (/usr/lib/systemd/system/nfs-server.service; enabled; ...
     Active: active (exited) since Thu 2026-11-19 10:33:08 -03; 4s ago
```

`active (exited)` es lo normal: el trabajo lo hace el kernel, y el servicio solo lo prende.

> **Nota docente:** salida recortada del `systemctl status`: se dejaron las líneas `Loaded` y `Active`. El servicio de NFS en Debian 13 es `nfs-server` (versión 2.8.3 del paquete). El paquete crea un `/etc/exports` con solo comentarios. La OVA de Rocky no trae `nfs-utils`; se instala en el cliente al montar.

---

<a id="el_archivo_etc_exports"></a>

### El archivo `/etc/exports`

En el servidor, `/etc/exports` lista qué directorios se ofrecen y a quién. Una línea por directorio:

```text
directorio   cliente(opciones)
```

Creamos el directorio y lo ofrecemos solo a la IP de Rocky (Debian):

```text
sudo mkdir -p /srv/nfs/compartido
$ echo "/srv/nfs/compartido 192.168.50.20(rw,sync,no_subtree_check)" | \
    sudo tee -a /etc/exports
/srv/nfs/compartido 192.168.50.20(rw,sync,no_subtree_check)
```

Entre el cliente y el paréntesis no va ningún espacio. Conviene exportar a la IP del cliente y no a toda la red.

> **Nota docente:** el comentario del `/etc/exports` que deja Debian trae `no_subtree_check` en sus ejemplos; el laboratorio lo copia y no se profundiza. El espacio entre el cliente y el paréntesis no se probó acá: según `man exports`, cambia el sentido de la línea (aplica las opciones a todos); conviene decirlo de palabra.

---

<a id="opciones_de_una_exportacion"></a>

### Opciones de una exportación

| Opción | Qué hace |
| --- | --- |
| `rw` | el cliente puede leer y escribir |
| `ro` | el cliente solo puede leer |
| `sync` | el servidor confirma cuando ya escribió en el disco |
| `root_squash` | root del cliente se trata como un usuario sin privilegios |

`root_squash` está activa aunque no la escribas: root del cliente no es root en el servidor, y lo que crea queda a nombre de `nobody`.

Con `ro`, el cliente monta igual y `mount` sigue mostrando `rw`. El error aparece al escribir: `Sistema de ficheros de sólo lectura`.

> **Nota docente:** probado: con la exportación en `ro`, `findmnt` en Rocky mostró `rw` y `touch` dio `Sistema de ficheros de sólo lectura`, también como root. Es el servidor el que rechaza, no el montaje del cliente. `sync` hace que el servidor conteste después de escribir en disco (el contrario, `async`, no se probó).

---

<a id="aplicar_los_cambios_con_exportfs"></a>

### Aplicar los cambios con `exportfs`

Cambiar `/etc/exports` no alcanza: hay que decirle al servidor que lo vuelva a leer. Se hace con `exportfs` (Debian):

```text
sudo exportfs -ra
$ sudo exportfs -v
/srv/nfs/compartido
        192.168.50.20(sync,...,sec=sys,rw,secure,root_squash,no_all_squash)
```

`-r` vuelve a leer el archivo y `-a` aplica todas las líneas. `-v` muestra lo que hay en vigencia, con las opciones completas.

> **Nota docente:** la salida de `exportfs -v` está recortada en el medio: la línea real es `192.168.50.20(sync,wdelay,hide,no_subtree_check,sec=sys,rw,secure,root_squash,no_all_squash)`. Ahí se ve que `root_squash` figura sin haberla escrito. No hizo falta reiniciar el servicio.

---

<a id="montar_desde_el_cliente"></a>

### Montar desde el cliente

En Rocky (la OVA no trae las herramientas de cliente de NFS):

```text
sudo dnf install nfs-utils
sudo mkdir -p /mnt/nfs
sudo mount -t nfs debian:/srv/nfs/compartido /mnt/nfs
$ findmnt -o TARGET,SOURCE,FSTYPE /mnt/nfs
TARGET   SOURCE                     FSTYPE
/mnt/nfs debian:/srv/nfs/compartido nfs4
$ cat /mnt/nfs/prueba.txt
archivo de prueba en debian
```

El origen es `servidor:directorio`. Para soltarlo, `sudo umount /mnt/nfs`, como en la [clase 12](../clase12.html#/mount_y_umount).

Si el servidor está caído, `mount` se queda esperando y no muestra ningún mensaje.

> **Nota docente:** en el servidor había un `prueba.txt` creado antes con `sudo tee`. El `mount` con el servidor caído esperó 27 segundos hasta que lo cortó el `timeout 30` de la prueba, sin escribir nada; con `-o vers=4.2` pasó lo mismo. No es un cuelgue del equipo: el comando sigue esperando. El tipo del montaje salió `nfs4` y la versión negociada fue la 4.2 (en `findmnt` sin `-o` y en `nfsstat -m`). El nombre `debian` lo resuelve `/etc/hosts`.

---

<a id="quien_es_el_dueno"></a>

### ¿Quién es el dueño?

NFS no manda nombres de usuario: manda el número de UID. El servidor lo traduce con su propio `/etc/passwd`, como vimos en la [clase 8](../clase8.html#/numeros_y_nombres).

`usuario` de Rocky y `cristian` de Debian tienen el UID 1000, así que NFS los empareja sin que se note. Un archivo que crea `usuario` en Rocky aparece en Debian a nombre de `cristian`:

```text
$ ls -l /srv/nfs/compartido        (en Debian)
-rw-r--r-- 1     1500     1500  0 nov 19 10:33 de-1500.txt
-rw-r--r-- 1 cristian cristian 29 nov 19 10:33 de-usuario.txt
```

El `de-1500.txt` lo creó en Rocky `prueba1500`, un usuario con UID 1500. Debian no tiene ningún usuario 1500 y muestra el número.

> **Nota docente:** salida recortada: el registro lista también `prueba.txt` (de root) y otros archivos de las pruebas. En Rocky, el mismo `ls -l` mostró `prueba1500` en `de-1500.txt` y `usuario` en `de-usuario.txt`. `prueba1500` es un usuario de prueba creado en Rocky con `useradd -u 1500`; para escribir hubo que abrir el directorio del servidor con `chmod 777`. Con un usuario 1600 creado solo en Debian, pasó lo contrario: en Rocky se ve el número `1600`. En el laboratorio no hace falta crear usuarios: alcanza con explicar la idea. Si sale el tema de seguridad: NFS cree el UID que le manda el cliente, sin contraseña (`sec=sys`), así que quien administra un cliente puede hacerse pasar por otro usuario. Por eso se usa entre equipos de confianza; lo que lo resuelve es Kerberos, fuera del curso.

---

<a id="montaje_permanente"></a>

### Montaje permanente

Para que el montaje esté al arrancar, va en `/etc/fstab`, como en la [clase 12](../clase12.html#/etc_fstab). En Rocky:

```text
debian:/srv/nfs/compartido /mnt/nfs nfs defaults,_netdev 0 0
```

`_netdev` le avisa a systemd que es un montaje de red y que tiene que esperar a que haya red.

Se prueba antes de reiniciar con `sudo mount -a`, como en [probar antes de reiniciar](../clase12.html#/probar_antes_de_reiniciar).

Existe `autofs`, que monta el directorio recién cuando alguien lo usa y lo suelta después. Hoy solo lo nombramos.

> **Nota docente:** probado con `defaults,_netdev,nofail`: `mount -a` montó y, tras reiniciar Rocky, el montaje estaba hecho (`mnt-nfs.mount` en `active (mounted)`). Con el servidor caído y `nofail`, Rocky arrancó igual, pero la unidad `mnt-nfs.mount` esperó 90 segundos, falló por tiempo y dejó el sistema en `degraded`. La diapositiva muestra `_netdev` sin `nofail`, como se acordó; ese caso (arrancar sin `nofail` con el servidor caído) NO se probó. Si preguntan, ver el apunte docente. `autofs` solo nombrado, sin configuración.

---

<a id="consultas"></a>

### Consultas

Repaso de lo que vimos:

- Qué es NFS y por qué la versión 4 usa solo el 2049
- `/etc/exports`, sus opciones y `exportfs -ra`
- Montar con `mount -t nfs`
- El dueño sale del número de UID
- Montaje permanente con `_netdev`

---

<a id="samba"></a>

## Samba

---

<a id="samba_y_el_protocolo_smb"></a>

### Samba y el protocolo SMB

Samba es el programa que hace que un equipo Linux hable SMB, el protocolo de Windows para compartir archivos. Por eso sirve cuando entre los clientes hay Windows. También sirve entre Linux.

Samba tiene dos servicios:

- `smbd`: comparte los archivos. Usa los puertos TCP 445 y 139.
- `nmbd`: anuncia el nombre del equipo en la red. Usa los puertos UDP 137 y 138.

A diferencia de NFS, el acceso se hace con un usuario y una contraseña.

¿Y CIFS? Es el nombre que le dio Microsoft a una versión vieja de SMB, la 1, en los años noventa. El nombre quedó en Linux: el cliente del kernel se llama `cifs`, el paquete es `cifs-utils` y se monta con `mount -t cifs`. Pero hoy ese cliente habla SMB 3. CIFS y SMB son el mismo protocolo en distintas versiones.

> **Nota docente:** probado: con `samba` instalado en Debian, `smbd` escuchó en el 139 y el 445 y `nmbd` en el 137 y 138 (UDP, por interfaz). Los dos servicios quedaron activos y habilitados. El paquete trae también `winbind` y `samba-ad-dc`, que no se usan. SMB1 está desactivado en esta versión: en el registro, un `mount` con `vers=1.0` dio `mount error(95): Operation not supported`. El `mount -t cifs` de la prueba negoció `vers=3.1.1` (se ve en `findmnt`). En kernels recientes también existe `mount -t smb3`; no se probó.

---

<a id="instalar_samba"></a>

### Instalar Samba

En Debian:

```text
sudo apt install samba
```

El paquete instala los servicios y los deja corriendo. Todavía no comparte nada: eso se define en `/etc/samba/smb.conf`.

En Rocky, que va a ser el cliente, se instalan dos paquetes más adelante: `samba-client` y `cifs-utils`.

> **Nota docente:** el paquete de Debian 13 es Samba 4.22.11. La prueba instaló además `smbclient` para probar en el propio servidor (`smbclient -L localhost -N`); el laboratorio no lo necesita. El `smb.conf` que deja Debian trae secciones `[homes]`, `[printers]` y `[print$]` de ejemplo. Por `[homes]`, la lista de recursos muestra también un recurso con el nombre del usuario.

---

<a id="un_recurso_en_smb_conf"></a>

### Un recurso en `smb.conf`

`/etc/samba/smb.conf` tiene una sección `[global]` y un bloque por cada recurso compartido. El nombre entre corchetes es el nombre con el que se ofrece.

Creamos el directorio (Debian):

```text
sudo mkdir -p /srv/samba/compartido
sudo chown cristian:cristian /srv/samba/compartido
```

Y agregamos al final de `smb.conf`:

```text
[compartido]
   path = /srv/samba/compartido
   read only = no
   valid users = cristian
```

- `path`: el directorio que se ofrece.
- `read only = no`: se puede escribir.
- `valid users`: quién puede entrar.

Para que Samba lo tome: `sudo systemctl reload smbd`.

> **Nota docente:** en la prueba el bloque se agregó con `printf ... | sudo tee -a /etc/samba/smb.conf`; en el laboratorio se puede usar un editor. El `reload` alcanzó para que apareciera el recurso nuevo, sin reiniciar. Sin `read only = no`, el recurso queda de solo lectura (se probó el efecto, en Permisos). Salvo la contraseña, esta es la configuración mínima: nada de `create mask` ni de grupos.

---

<a id="usuarios_de_samba"></a>

### Usuarios de Samba

Samba lleva su propia lista de usuarios y contraseñas, aparte de `/etc/shadow`. El usuario tiene que existir primero en Linux, y después se lo agrega a Samba (Debian):

```text
sudo smbpasswd -a cristian
$ sudo pdbedit -L
cristian:1000:cristian
```

`smbpasswd` pide la contraseña de Samba, que puede ser distinta de la del sistema.

Sin este paso, entrar da error aunque la contraseña sea la del sistema:

```text
tree connect failed: NT_STATUS_ACCESS_DENIED
```

> **Nota docente:** `pdbedit -L` lista los usuarios de Samba; con la base vacía no mostró nada y el acceso con `cristian` dio ese `NT_STATUS_ACCESS_DENIED`. En el registro, `smbpasswd` se corrió con `-s` y la contraseña por entrada estándar (`Added user cristian.`); acá el comando se muestra interactivo y su salida no se probó así. La contraseña de prueba no va en las diapositivas.

---

<a id="revisar_la_configuracion_con_testparm"></a>

### Revisar la configuración con `testparm`

`testparm` lee `smb.conf` y avisa si tiene errores. También muestra cómo lo interpretó Samba. Conviene correrlo antes de cada `reload`:

```text
$ testparm -s
Load smb config files from /etc/samba/smb.conf
Loaded services file OK.
...
[compartido]
	path = /srv/samba/compartido
	read only = No
	valid users = cristian
```

Si hay un error de escritura, lo marca en el momento.

> **Nota docente:** salida recortada y compuesta: las dos primeras líneas son del primer `testparm -s` (antes de agregar el recurso) y el bloque `[compartido]` es del final de la salida con el recurso ya agregado. El resto son los parámetros globales y los bloques `[homes]`, `[printers]` y `[print$]`. `testparm -s` no muestra los valores que son el de fábrica: en la prueba con `read only = yes` el bloque `[compartido]` no listó la línea. «Si hay un error, lo marca» es el comportamiento documentado; no se provocó un error de sintaxis en la prueba.

---

<a id="acceder_desde_linux_smbclient"></a>

### Acceder desde Linux: `smbclient`

En Rocky se instalan las herramientas de cliente:

```text
sudo dnf install samba-client cifs-utils
```

`smbclient` funciona como un cliente de FTP: lista los recursos y copia archivos.

```text
$ smbclient -L //debian -U cristian
	Sharename       Type      Comment
	---------       ----      -------
	print$          Disk      Printer Drivers
	compartido      Disk      
	IPC$            IPC       IPC Service (Samba 4.22.11-Debian-4.22.11+dfsg-0+deb13u1)
	cristian        Disk      Home Directories
SMB1 disabled -- no workgroup available
```

Con `-L` se listan los recursos; el nuestro es `compartido`.

> **Nota docente:** `smbclient` pide la contraseña; en el registro se pasó con `-U cristian%contraseña` y no sale en las diapositivas. El recurso `cristian` aparece por el bloque `[homes]` del `smb.conf` de Debian. El mensaje de `SMB1 disabled` es normal: SMB1 está apagado. La OVA de Rocky no trae `samba-client` ni `cifs-utils`; la instalación trajo cinco paquetes nuevos y actualizó tres bibliotecas.

---

<a id="copiar_con_smbclient"></a>

### Copiar con `smbclient`

El mismo comando entra a un recurso y acepta órdenes con `-c`:

```text
$ smbclient //debian/compartido -U cristian \
    -c 'ls; put /etc/hostname desde-rocky.txt; ls'
putting file /etc/hostname as \desde-rocky.txt (0,2 kB/s) ...
...
  desde-rocky.txt                     A        1  Thu Nov 19 10:41:56 2026
  hola-debian.txt                     N       18  Thu Nov 19 10:41:41 2026
```

El archivo quedó en el servidor. `put` sube y `get` baja. Las dos órdenes `ls` muestran el directorio antes y después.

> **Nota docente:** salida recortada: se quitaron las líneas `.` y `..`, el primer `ls` (que solo mostraba `hola-debian.txt`) y las líneas de bloques libres. La línea de `putting file` quedó cortada al final. El archivo `desde-rocky.txt` salió con `x` para el dueño en el servidor (`-rwxr--r--`), efecto de `map archive`, que viene de fábrica en Samba (ver el apunte). No se probó `get`.

---

<a id="acceder_desde_linux_mount_t_cifs"></a>

### Acceder desde Linux: `mount -t cifs`

`mount -t cifs` monta el recurso como una carpeta más, igual que NFS. En Rocky:

```text
sudo mkdir -p /mnt/samba
sudo mount -t cifs //debian/compartido /mnt/samba \
    -o username=cristian,uid=usuario,gid=usuario
$ ls -l /mnt/samba
-rwxr-xr-x. 1 usuario usuario  1 nov 19 10:41 desde-rocky.txt
-rwxr-xr-x. 1 usuario usuario 18 nov 19 10:41 hola-debian.txt
```

El comando pide la contraseña de Samba.

`uid=` y `gid=` hacen que el cliente muestre los archivos como de `usuario`. Sin ellos, todo aparece de root y `usuario` no puede escribir.

> **Nota docente:** salida recortada del `ls -l`; el registro tiene tres archivos más. En la prueba el `mount` llevó `password=...` en vez de pedirla; sin `password=` pide la contraseña según `man mount.cifs`, pero no se probó. Probado sin `uid=` ni `gid=`: todo de root, `usuario` recibió `Permiso denegado` al crear un archivo, y root pudo. Con `uid=` y `gid=`, `usuario` escribió. Esas dos opciones solo cambian cómo lo ve el cliente: en el servidor los archivos quedan a nombre del usuario de Samba (`cristian`). Ver el apunte.

---

<a id="montaje_permanente_con_archivo_de_credenciales"></a>

### Montaje permanente con archivo de credenciales

En `/etc/fstab`, que cualquiera puede leer, no conviene dejar la contraseña. Se guarda en un archivo aparte, que solo lee root (Rocky):

```text
sudo nano /root/.smb-compartido
username=cristian
password=la-contraseña-de-samba
$ sudo chmod 600 /root/.smb-compartido
$ sudo ls -l /root/.smb-compartido
-rw-------. 1 root root 37 nov 19 10:42 /root/.smb-compartido
```

Y la línea de `/etc/fstab`, que va entera en una sola línea:

```text
//debian/compartido /mnt/samba cifs credentials=/root/.smb-compartido,uid=usuario,gid=usuario,_netdev 0 0
```

> **Nota docente:** las dos líneas del archivo van dentro del editor, no son comandos. El `37` del `ls -l` es el tamaño del archivo de la prueba y cambia con la contraseña. En el registro la línea de `fstab` llevaba además `nofail`; con ella Rocky montó el recurso al reiniciar. Sin `nofail` y con el servidor de Samba funcionando no se esperan problemas, pero no se probó. Como en NFS, la diapositiva muestra `_netdev` sin `nofail`. La línea de `fstab` es larga: en el HTML conviene dividir el bloque.

---

<a id="consultas_2"></a>

### Consultas

Repaso de lo que vimos:

- Qué es Samba y qué hacen `smbd` y `nmbd`
- Un recurso en `smb.conf`
- Usuarios de Samba con `smbpasswd`
- `testparm`
- `smbclient` y `mount -t cifs`
- El archivo de credenciales

---

<a id="otras_formas_de_compartir"></a>

## Otras formas de compartir

---

<a id="montar_un_directorio_por_ssh_sshfs"></a>

### Montar un directorio por SSH (SSHFS)

SSHFS monta un directorio de otro equipo usando solo SSH. No hay que instalar ni configurar un servidor nuevo: alcanza con que el otro equipo ya acepte SSH. Es la misma idea que abrir `sftp://` en el explorador de archivos de la [clase 18](../clase18.html#/sftp_desde_el_explorador_de_archivos), pero montada en una carpeta.

Esta vez al revés: el servidor es Rocky y el cliente es Debian. En Debian, con la clave ya copiada a Rocky como en la [clase 18](../clase18.html#/copiar_la_clave_al_servidor):

```text
sudo apt install sshfs
mkdir ~/remoto
sshfs usuario@rocky:/home/usuario ~/remoto
$ ls -l ~/remoto
-rw-r--r-- 1 cristian cristian   17 nov 19 10:44 de-rocky.txt
-rw-r--r-- 1 cristian cristian 4674 nov 19 10:32 red-interna.sh
fusermount -u ~/remoto
```

En Rocky no se instala nada: atiende `sftp-server`, que ya trae SSH.

> **Nota docente:** salida recortada del `ls -l`. El primer `ssh usuario@rocky` pregunta por la huella del equipo (se aceptó con `StrictHostKeyChecking=accept-new` en la prueba). En el registro la clave pública de Debian se pasó a Rocky desde el anfitrión; `ssh-copy-id` no se probó. En Debian 13, `fusermount` es un enlace a `fusermount3`, y desmontar anduvo con `fusermount -u`, con `fusermount3 -u` y con `umount`, sin `sudo`. Para que Rocky actúe de servidor no hubo que tocar nada: durante el montaje se vio el proceso `/usr/libexec/openssh/sftp-server`. El montaje permanente de SSHFS queda solo nombrado: pide más pasos (`user_allow_other` en `/etc/fuse.conf`, la huella en el `known_hosts` de root y una unidad `automount`). En Rocky, `fuse-sshfs` no está sin EPEL.

---

<a id="cuando_conviene_sshfs"></a>

### ¿Cuándo conviene SSHFS?

Conviene cuando:

- El otro equipo ya acepta SSH.
- Es un acceso ocasional, de un usuario.
- No querés instalar ni abrir nada en el servidor.

No conviene como forma de compartir con muchos equipos o con Windows: para eso, NFS o Samba.

Los permisos son los del usuario remoto. Con `usuario`, el `/etc` de Rocky se lee pero no se escribe:

```text
sshfs usuario@rocky:/etc ~/remoto
$ cat ~/remoto/shadow
cat: /home/cristian/remoto/shadow: Permiso denegado
```

> **Nota docente:** el ejemplo es de un montaje de `usuario@rocky:/etc`: `hosts` se leyó, escribir en `hosts` dio `Permiso denegado` y `shadow` también. Con `usuario@rocky:/home` se vio que el directorio de otro usuario (`otroremoto`, con UID 1700) figuraba pero no se podía abrir. Sin montaje permanente ni rendimiento comparado: no se midió nada, y «ocasional» es criterio, no una medición.

---

<a id="iscsi_compartir_un_disco"></a>

### iSCSI: compartir un disco

NFS y Samba comparten archivos: el servidor maneja el sistema de archivos. iSCSI comparte un disco entero, por la red.

- El servidor (*target*) ofrece un disco.
- El cliente (*initiator*) lo ve como un `/dev/sdX` más: lo particiona, lo [formatea](../clase12.html#/mkfs) y lo monta.

Como el sistema de archivos lo maneja el cliente, dos clientes no pueden montar el mismo disco a la vez sin romper los datos. Se usa en almacenamiento de servidores y de virtualización.

Hoy solo lo nombramos.

> **Nota docente:** texto base del anexo de la clase 13, sección «iSCSI». Sin práctica ni configuración. Es la primera diapositiva que se saca si la clase queda larga. «Se usa en virtualización y almacenamiento» es dato de contexto, sin probar.

---

<a id="consultas_3"></a>

### Consultas

Repaso de lo que vimos:

- SSHFS: montar por SSH, sin servidor nuevo
- Cuándo conviene SSHFS
- Archivos o disco: NFS y Samba frente a iSCSI

---

<a id="permisos"></a>

## Permisos

---

<a id="dos_capas"></a>

### Dos capas

Para escribir en un recurso compartido hay que pasar dos controles:

- El recurso compartido: `rw` o `ro` en NFS, `read only` en Samba.
- El sistema de archivos del servidor: los permisos del directorio, como en la [clase 9](../clase9.html#/permisos_en_un_directorio).

Gana el más restrictivo. Con Samba:

| `read only` | Dueño del directorio en el servidor | Resultado en el cliente |
| --- | --- | --- |
| `no` | root, permisos 755 | `Permiso denegado` |
| `yes` | `cristian` | `Permiso denegado` |
| `no` | `cristian` | escribe |

```text
$ touch /mnt/nfs/de-usuario.txt
touch: no se puede efectuar `touch' sobre '/mnt/nfs/de-usuario.txt': Permiso denegado
```

Lo mismo pasa con NFS en `rw` y el directorio de root: hasta que no se hace `chown` en el servidor, `usuario` no puede escribir.

> **Nota docente:** la tabla sale de la prueba con Samba y `uid=usuario,gid=usuario`: con `read only = no` y el directorio de root, escribir dio `Permiso denegado` (por `smbclient`, `NT_STATUS_ACCESS_DENIED`); con el directorio de `cristian` y `read only = yes`, también. El ejemplo de `touch` es de NFS (Rocky, exportación en `rw`, directorio de root): tras `chown cristian /srv/nfs/compartido` en Debian, `usuario` pudo escribir. El `touch` corrido como root en el montaje de Samba también dio `Permiso denegado`. La línea de error es larga y puede desbordar el marco: revisar al pasar al HTML.

---

<a id="consultas_4"></a>

### Consultas

Repaso de lo que vimos:

- Dos capas: el recurso compartido y los permisos del directorio
- Gana la más restrictiva

---

<a id="cierre"></a>

## Cierre

---

<a id="nfs_samba_o_sshfs"></a>

### ¿NFS, Samba o SSHFS?

|  | NFS | Samba | SSHFS |
| --- | --- | --- | --- |
| Sirve para | Linux con Linux | Windows y Linux | acceso ocasional por SSH |
| Se instala | servidor: `nfs-kernel-server`; cliente: `nfs-utils` | servidor: `samba`; cliente: `samba-client` y `cifs-utils` | cliente: `sshfs`; en el servidor nada |
| Dueño de los archivos | el UID del cliente | el usuario de Samba | el usuario SSH |
| Puerto | 2049 | 445 | 22 |

> **Nota docente:** los nombres de paquetes son los de Debian 13 en el servidor y los de Rocky 9.8 en el cliente, salvo `sshfs` (Debian). El puerto de SSHFS es el de SSH, que ya vimos en la clase 18. Samba también usa el 139; el 445 es el de SMB moderno.

---

<a id="resumen"></a>

### Resumen

- Compartir en red hace aparecer un directorio de un equipo en otro. El servidor lo ofrece y el cliente lo monta con `mount`.
- NFS: `/etc/exports`, `exportfs -ra` y `mount -t nfs`, con la versión 4 en el puerto 2049. El dueño sale del UID.
- Samba: un recurso en `smb.conf`, un usuario con `smbpasswd`, `testparm` y `mount -t cifs` o `smbclient`.
- SSHFS monta por SSH, sin instalar nada en el servidor. iSCSI comparte un disco y no archivos.
- Hay dos capas de permisos, la del recurso y la del directorio, y gana la más restrictiva.
- Conviene exportar a la IP del cliente. `root_squash` viene activa: root del cliente no es root en el servidor.

---

<a id="labs"></a>

## Actividades prácticas y laboratorios

---

<a id="labs_clase"></a>

### Actividad práctica: Laboratorios 20.1 y 20.2

Los dos laboratorios arman la red interna entre las dos VM, con Debian como servidor y Rocky como cliente:

- Laboratorio 20.1, NFS: exportar un directorio a la IP de Rocky, montarlo, escribir y ver qué pasa con un archivo de root. Al final, SSHFS al revés: Rocky ofrece su directorio y Debian lo monta.
- Laboratorio 20.2, Samba: un recurso en `smb.conf`, un usuario de Samba y el acceso desde Rocky con `smbclient` y `mount -t cifs`.

Sin montaje permanente en la práctica: queda en la teoría.

[Laboratorio 20.1: NFS y SSHFS](https://github.com/kity-linuxero/linux410-labs/blob/main/lab20/lab20.1.md)

[Laboratorio 20.2: Samba](https://github.com/kity-linuxero/linux410-labs/blob/main/lab20/lab20.2.md)

> **Nota docente:** los laboratorios están escritos y probados en las VM el 2026-11-20 (validación); los enlaces funcionan cuando se haga el push de `linux410-labs`. Cada laboratorio se puede hacer sin el otro: solo suponen la Debian con SSH del Laboratorio 3 y la OVA de Rocky, y arman la red interna a mano, como el Laboratorio 18. En la OVA de Rocky hay que instalar `nfs-utils`, `samba-client` y `cifs-utils`. Las numeraciones 20.1 y 20.2 siguen la de los laboratorios, que va una atrás de la de las clases.

---

<a id="referencias"></a>

### Referencias

- Ayuda local: `man exports`, `man nfs`, `man smb.conf`, `man mount.cifs`, `man sshfs`.
- Samba: [wiki del proyecto](https://wiki.samba.org/).
- Debian: [wiki sobre NFS](https://wiki.debian.org/NFS) y [wiki sobre Samba](https://wiki.debian.org/Samba).

> **Nota docente:** las tres URL respondieron 200 el 2026-11-19. En la prueba los manuales estaban instalados con los paquetes; `man nfs` y `man mount.cifs` dependen de `nfs-common`/`nfs-utils` y `cifs-utils`. Si algún enlace falla, queda el nombre de la página man.

---

<a id="fin"></a>


