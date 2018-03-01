<b>OBJETIVO <br>
Facilitar la instalación y despliegue del producto en un entorno operativo basado en:

• Ubuntu GNU/Linux<br>
• Tomcat7<br>
• Oracle Java 7<br>
• Apache2<br>
• MySQL (solo servidores de base de datos)<br>
• Postfix<br>
• Varnish (solo fronteras)<br>
• Optimizadores de imagenes JPG y PNG
 

La instalación y configuración de Ubuntu está fuera del alcance de este documento y se presupone instalado, actualizado y operativo en forma básica (SSH server), listo para que se instalen los paquetes mencionados en la lista anterior.

<b>PAQUETES DE SOFTWARE NECESARIOS

&emsp; • Ubuntu 16.04 LTS server 64 bits con:

&emsp; &emsp;◦ Apache 2.4.17 o superior (WP y Fronts)<br>
&emsp; &emsp;◦ Tomcat7 (WP, Fronts y server donde corra la aplicación de estadisticas/rankings)<br>
&emsp; &emsp;◦ Oracle Java 7 (en todos los servers con OpenCMS/CMS-Medios)<br>
&emsp; &emsp;◦ MySQL Server Distrib 5.7.xx (solo en los servidores de bases de datos)<br>
&emsp; &emsp;◦ Postfix<br>
&emsp; &emsp;◦ Varnish varnish-3.0.7 revision f544cd8 (Ubuntu Trusty version. Solo en los fronteras)<br>
&emsp; &emsp;◦ iperf (en todos los servidores)<br>
&emsp; &emsp;◦ hdparm (en todos los servidores)<br>
&emsp; &emsp;◦ zip (en todos los servidores)<br>
&emsp; &emsp;◦ wget (en todos los servidores)<br>
&emsp; &emsp;◦ NFS (kernel-server en el servidor de Storage, client/common en Fronteras)<br>
&emsp; &emsp;◦ ffmpeg version N-63893-gc69defd o posterior (solo en WP)<br>
&emsp; &emsp;◦ pngquant<br>
&emsp; &emsp;◦ jpegoptim<br>


<b>WORKPLACE y FRONTERAS

Para descargar e instalar Oracle Java7 y Apache2 hay que agregar dos repositorios:

&emsp;1_ sudo add-apt-repository ppa:webupd8team/java<br>
&emsp;2_sudo add-apt-repository ppa:ondrej/apache2
 

Si add-apt-repository falla, debe instalarse el siguiente paquete:

&emsp;1_ sudo apt-get install software-properties-common
 

Instalar los paquetes comunes al WorkPlace y los servidores Frontera:

&emsp;1_ sudo apt-get update<br>
&emsp;2_ sudo apt-get install apache2 tomcat7 oracle-java7-installer libapache2-mod-jk iperf hdparm zip wget htop nfs-<br>
&emsp;common postfix python-letsencrypt-apache libjpeg-dev git make gcc zlib1g-dev
 
 

<b>Nota:</b> Si el WorkPlace oficiará de Storage server, agregar al final de la línea 2 el paquete nfs-kernel-server.<br>
&emsp;&emsp;Si el server sera Frontera incluyendo Varnish, agregar el paquete varnish a la lista del apt-get install (linea 2).

 

 

Con todo esto correctamente instalado, verificar que versión de Java se toma por defecto en el sistema:

&emsp; 1_ Java RunTime<br>
&emsp;&emsp; 1_ sudo java -version<br>
&emsp; 1_ Java Compiler<br>
&emsp;&emsp; 1_ sudo javac -version<br>
 

Si la salida del comando de la línea Java RunTime no es

&emsp; 1_ Java(TM) SE Runtime Environment (build 1.7.0_76-b13)<br>
&emsp; 2_ Java HotSpot(TM) 64-Bit Server VM (build 24.76-b04, mixed mode)
 

se debe cambiar la versión de Java con el siguiente comando

&emsp; 1_ sudo /usr/bin/update-alternatives --config java
 

y seleccionar la que corresponda a Java RunTime de la lista, si ésta no figura por defecto.

 

Si solo existe la versión instalada, deberemos ver un mensaje como el siguiente:

There is only one alternative in link group java (providing /usr/bin/java): /usr/lib/jvm/java-7-oracle/jre/bin/java
Nothing to configure.
 

Instalacion ffmpeg
• Navegar con un web browser la URL https://www.johnvansickle.com/ffmpeg/

• Descargar con wget desde el hipervinculo ffmpeg-git-64bit-static.tar.xz en el directorio home del usuario en uso.

 

para obtener la ultima version disponible del paquete (GIT build).

 

• Descomprimir el tarball

• Esto creara un directorio llamado ffmpeg-git-YYYYMMDD-64bit-static donde YYYYMMDD corresponde a la fecha de compilacion del paquete en GIT.

• Realizar la copia del archivo que nos interesa para dejar el utilitario funcional y operativo

◦ sudo cp -p ffmpeg-git-YYYYMMDD-64bit-static/ffmpeg /usr/bin/ffmpeg

• Verificar su funcionamiento y version con

◦ ffmpeg -version

![](https://drive.google.com/open?id=1ECSF5duWKaXHuRt7UexuPyDC2PCu_pMD)

• Si todo resulto bien, deberia verse una salida similar a la siguiente:

 

ffmpeg version N-83189-gd5d474aea5-static http://johnvansickle.com/ffmpeg/  Copyright (c) 2000-2017 the FFmpeg developers
built with gcc 5.4.1 (Debian 5.4.1-4) 20161202
configuration: --enable-gpl --enable-version3 --enable-static --disable-debug --disable-ffplay --disable-indev=sndio --disable-outdev=sndio --cc=gcc-5 --enable-fontconfig --enable-frei0r
--enable-gnutls --enable-gray --enable-libass --enable-libfreetype --enable-libfribidi --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenjpeg --ena
ble-libopus --enable-librtmp --enable-libsoxr --enable-libspeex --enable-libtheora --enable-libvidstab --enable-libvo-amrwbenc --enable-libvorbis --enable-libvpx --enable-libwebp --enable
-libx264 --enable-libx265 --enable-libxvid --enable-libzimg
libavutil      55. 44.100 / 55. 44.100
libavcodec     57. 75.100 / 57. 75.100
libavformat    57. 62.100 / 57. 62.100
libavdevice    57.  2.100 / 57.  2.100
libavfilter     6. 69.100 /  6. 69.100
libswscale      4.  3.101 /  4.  3.101
libswresample   2.  4.100 /  2.  4.100
libpostproc    54.  2.100 / 54.  2.100
 

 

Instalacion jpegoptim y pngquant
Utilizar la guia de instalacion detallada existente en la Wiki de TFSLA/CMS-Medios

https://projects-308321000001771055.wiki.zoho.com/Instalacion-paquetes-jpegoptim-y-pngquant-en-Ubuntu.html

 

 

Instalacion de Varnish (solo en fronteras)
Se utilizara la version 3.0.7, ultima vigente para Ubuntu Trusty

Para su instalacion, proceder segun los siguientes pasos

• Agregar firma digital del repositorio en Trusty

◦ wget -O - https://repo.varnish-cache.org/GPG-key.txt | sudo apt-key add

 

• Editar el archivo /etc/apt/sources.list y agregar la siguiente linea al final del archivo

◦ deb http://repo.varnish-cache.org/ubuntu trusty varnish-3.0

 

• Guardar los cambios y ejecutar

◦ sudo apt-get update

◦ sudo apt-get install -t trusty varnish libvarnishapi1=3.0.7-1~trusty

 

• Una vez instalado, proceder a retener estos paquetes en la version que poseen para evitar que futuras actualizaciones los modifiquen por la version 4 que no es compatible con el codigo del archivo de reglas Varnish que se esta utilizando para CMS-Medios.

◦ sudo apt-mark hold varnish libvarnishapi1=3.0.7-1~trusty