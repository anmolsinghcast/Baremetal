# Baremetal — Resolución de la práctica
## Anmol José Singh Castiñeira

> **Nota sobre la elaboración:** He utilizado ChatGPT para mejorar ligeramente la maquetación y la claridad de las explicaciones de este documento. Las capturas y los textos originales son míos, y la práctica la he resuelto yo.

## 1. Descarga y despliegue de la máquina

Descargo el ZIP de Baremetal desde Docker Labs.

![Descarga de Baremetal](baremetal_assets/p1_img1.png)

Descomprimo el ZIP:

![Descompresión del ZIP](baremetal_assets/p1_img2.png)

Doy permisos de ejecución al script `auto_deploy.sh`:

![Permisos de ejecución](baremetal_assets/p1_img3.png)

Despliego la máquina con el script:

![Despliegue de la máquina](baremetal_assets/p1_img4.png)

Una vez iniciada, aparece un mensaje que indica la dirección IP de la máquina:

![IP de la máquina](baremetal_assets/p2_img1.png)

## 2. Comprobación de conectividad y reconocimiento

Creo una carpeta de trabajo y entro en ella:

![Carpeta de trabajo](baremetal_assets/p2_img2.png)

Compruebo la conectividad con la máquina haciendo ping a su IP:

![Comprobación de conectividad](baremetal_assets/p2_img3.png)

Hago un escaneo rápido para identificar los puertos abiertos, sin profundizar en la información de cada servicio y limitando la salida a los puertos abiertos:

![Escaneo rápido de puertos](baremetal_assets/p2_img4.png)

Solo está abierto el puerto `80/tcp`, con un servicio HTTP. Por eso, hago un escaneo más detallado de ese puerto y guardo la respuesta en un archivo `.txt`:

![Escaneo detallado del puerto 80](baremetal_assets/p3_img1.png)

La versión del servicio HTTP es `SimpleHTTPServer` en Python 3.11.2. El título de la página menciona que se trata de un IPMI bajo exposición.

Ejecuto `whatweb` sobre la máquina para obtener información sobre la página que está sirviendo:

![Ejecución de WhatWeb](baremetal_assets/p3_img2.png)

Entro en la página desde el navegador y encuentro una página estática que aporta información útil para continuar con el reto:

![Página informativa sobre IPMI](baremetal_assets/p3_img3.png)

La página menciona que IPMI suele trabajar sobre el puerto `623/UDP` y también explica qué son el BMC y la función SOL.

Como el escaneo anterior se centraba en puertos TCP, el puerto 623 no aparecía. Hago ahora un escaneo de ese puerto UDP para comprobar si está abierto:

![Escaneo del puerto 623 UDP](baremetal_assets/p3_img4.png)

Compruebo que el puerto está abierto. Más abajo, la página menciona la vulnerabilidad `CVE-2013-4786`, relacionada con un problema de autenticación en RAKP de IPMI 2.0.

## 3. Obtención de credenciales mediante Metasploit

Ejecuto la consola de Metasploit y busco un módulo para explotar la vulnerabilidad:

![Búsqueda del módulo en Metasploit](baremetal_assets/p4_img1.png)

Pongo en uso el módulo y configuro la IP del equipo objetivo:

![Configuración del objetivo](baremetal_assets/p4_img2.png)

No modifico ningún otro parámetro y ejecuto el módulo:

![Ejecución del módulo](baremetal_assets/p4_img3.png)

Al ejecutarlo, obtengo el hash del usuario `admin` y la contraseña `calvin`. Anoto el usuario y la contraseña en un archivo `.txt`:

![Credenciales obtenidas](baremetal_assets/p4_img4.png)

Abro la consola remota con `ipmitool`:

![Consola remota mediante ipmitool](baremetal_assets/p4_img5.png)

## 4. Reinicio y acceso mediante GRUB

Ejecuto `help` para consultar los comandos disponibles. Al intentar ejecutar `whoami`, me pide autenticación, pero la contraseña que había encontrado no funciona para ese inicio de sesión.

![Comandos disponibles y autenticación](baremetal_assets/p5_img1.png)

El mensaje también indica que debo utilizar el controlador de gestión para reiniciar el servidor. Dejo esa terminal abierta y, desde una terminal nueva, reinicio la máquina mediante el BMC:

![Reinicio de la máquina mediante BMC](baremetal_assets/p5_img2.png)

Cuando se reinicia, en la terminal que había dejado abierta aparece el menú de GRUB:

![Menú de GRUB](baremetal_assets/p5_img3.png)

Pulso `e` para editar la entrada.

![Edición de la entrada de GRUB](baremetal_assets/p6_img1.png)

Como no sé exactamente qué tengo que introducir, escribo cualquier cosa para obtener una pista:

![Pista de GRUB](baremetal_assets/p6_img2.png)

Copio la línea que me indica y, cuando me lo pide, escribo `boot`:

![Modificación de la línea y arranque](baremetal_assets/p6_img3.png)

Cuando inicia, accedo directamente a una terminal como `root`:

![Terminal como root](baremetal_assets/p6_img4.png)

Ejecuto el comando indicado para ver la flag y doy por resuelto el reto:

![Flag del reto](baremetal_assets/p6_img5.png)
