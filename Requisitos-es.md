# Requisitos para GECOS v3
## Instalación
1. ¿Se ha podido completar el proceso de instalación? (hasta la expulsión del CD/DVD/USB y primer rearranque del equipo)
 * CD (si se ha conseguido crear una ISO para cd)
 * DVD
 * USB
1. ¿Se puede arrancar en modo UEFI?
1. ¿El menú de arranque detecta y permite iniciar los demás sistemas operativos que hubiera en el PC (windows o linux)?
1. ¿Se han conservado los datos de las demás particiones?	
1. ¿Se pueden reformatear y redimensionar particiones?
 * VFAT/FAT32
 * NTFS
 * EXT2, EXT3 y EXT4
1. ¿Hay rastros de archivos temporales innecesarios en la versión instalada?	
1. ¿Se puede iniciar sesión y acceder al directorio personal del usuario?	
1. ¿Tiene el usuario que ha hecho la instalación permisos de administración? (debe)	
1. ¿Hay otros usuarios superfluos?	
1. En el caso de haber conservado la partición /home de una versión previa de una GECOS v2:	
 * ¿Se han conservado los directorios de usuario y su contenido?
 * ¿Conserva su configuración de escritorio?
 * ¿Se observa un comportamiento anómalo de alguna de las aplicaciones que utilizaba en la versión previa?
1. ¿El uso de CPU y RAM es razonable? (El objetivo es que consuma lo mismo o menos que la distribución de la que se parte, en nuestro caso Lubuntu 16.04 o superior) (Debe arrancar en un equipo con menos de 1Gb de RAM)	

## Escritorio
1. ¿Aparece correctamente el fondo de pantalla? (Tiene que verse correctamente a distintas resoluciones y proporciones 4:3 y 16:9)
1. ¿Aparece el diálogo del asistente de configuración de GECOS en el arranque? 
1. ¿Deja de ejecutarse el asistente en el arranque cuando asi se indica?
1. ¿Se identifica un portátil mostrando los iconos de gestión de energía?
1. ¿Hay una manera clara de apagar el ordenador?
1. ¿Hay iconos para las tareas más importantes? (Al menos el home del usuario, acceso a “Mi equipo” y el navegador)
1. ¿El menú muestra la descripción y el nombre de cada programa? (Se comprueban las aplicaciones que se instalan por defecto, no todo el repositorio)
1. ¿Hay elementos superfluos en el menú?
1. ¿Hay alguna aplicación en el menú que no llegue a arrancar correctamente o produzca mensajes de error?
1. ¿Aparece automáticamente el Asistente de First Login? (impide que el usuario  utilice el puesto hasta que se aplican las políticas que le aplican)


## Aspecto

1. ¿Está personalizada la pantalla de arranque una vez instalada la distribución?
1. ¿Está personalizada la pantalla de login?
1. ¿Están personalizados los favoritos del navegador?
1. ¿Se encuentran configurados los tipos de letra por defecto adecuados? (los tipos por defecto de la distribución base [Lubuntu])
1. ¿El tema de escritorio permite distinguir los elementos activos o en primer plano?
1. ¿Es correcto el contraste incluso al resaltar iconos y menús con el cursor?


## Aplicaciones

1. Están instaladas las aplicaciones de base? (editor básico, navegador web, terminal)	
1. ¿Están todas las aplicaciones listas para su uso? (Se comprueba si se puede guardar en el perfil del usuario sin problemas de permisos)	
1. ¿Están las aplicaciones traducidas?	
1. ¿Permiten usar caracteres españoles y el euro?	
1. ¿Es posible conectarse a Internet?	
 * Con modem ADSL
 * Con WIFI
 * Con modem 3G
 * Con modem 4G
1. Funciona la seguridad WEP, WPA2 y 802.x?	
1. ¿Están asignados correctamente los tipos MIME en nautilus y en el navegador de Internet?	
1. ¿Se pueden reproducir todos los formatos de audio y video estándar?	
 * Audio: CD de música MP3 OGG Flac MPC AAF WMA
 * Video: DVD (protegido) VideoCD (VCD, SVCD, CVCD, KVCD) DivX, Xvid MKV AVI OGG WMV MPG, MPEG4, H264, H265
1. ¿Hay visores/editores para los archivos más usuales?	
 * Texto: TXT, PDF, DOC, RTF, ODT, PS, EPUB
 * Hoja de Cálculo: ODS, XLS
 * Presentaciones: ODP, PPT 
 * Gráficos: JPG, PNG, GIF, SVG, BMP 
 * Comprimidos: GZ, ZIP, RAR, 7z
 * Paquetería: DEB 


## Funcionalidades

1. ¿Se puede apagar el ordenador?
1. ¿Se puede suspender, hibernar y recuperar?
1. ¿Se muestran correctamente los mensajes durante el arranque?
1. ¿Son correctos los repositorios de paquetes?
1. ¿Se puede acceder a discos compartidos en red?
1. ¿Se puede acceder a impresoras compartidas?
1. ¿Se pueden compartir discos?
1. ¿Se pueden compartir impresoras?
1. ¿Se puede acceder a un CD/DVD?
1. ¿Se puede acceder a una memoria USB?
1. ¿Se puede acceder a una tarjeta SD?
1. ¿Se puede acceder a otras particiones?
1. ¿Funciona bien un ratón (incluida rueda)?
1. ¿Se puede configurar una impresora e imprimir?
1. ¿Se pueden ver videos en Flash? (instalando software adicional)
1. ¿Se puede visualizar contenido en HTML5? (gstreamer0.10-ffmpeg)
1. ¿Funciona la aceleración gráfica?
1. ¿Se puede usar el sistema sin aceleración gráfica?
1. ¿Se puede acceder a las fotos al conectar una cámara digital?
1. ¿Se puede acceder a los ficheros al conectar un teléfono móvil?
1. ¿Se puede utilizar el DNIe?
1. ¿Funciona la firma electrónica con certificados CERES?
1. ¿Se puede copiar un CD de datos?
1. ¿Se puede grabar sonido con el micrófono?
1. ¿Se puede usar una webcam?
1. ¿Se pueden transferir ficheros por Bluetooth?
1. ¿Se pueden realizar capturas de pantalla?
1. ¿Se puede usar un teléfono móvil como módem vía Bluetooth?
1. ¿Responde el navegador a URLs tipo apt://?
1. ¿Responde el navegador a URLs tipo e2dk://?
1. ¿Se puede hacer login contra LDAP? (Bien con el asistente o a mano)
1. ¿Se puede hacer login contra Active Directory? (Bien con el asistente o a mano)
1. ¿Se puede hacer login usando certificados en smartcard?
1. ¿Se le notifica al usuario la caducidad de su clave? (El mdm debe pedirlo si está configurado en el active directory)
1. ¿Se puede hacer login temporalmente con el ordenador desconectado de la red?
1. ¿Se puede acceder a unidades de red usando las mismas credenciales de login? (usuario y recursos están en el mismo dominio)
1. ¿Es posible enviar mensajes de administración al usuario? (similar a netsend de windows)
1. ¿Está funcionando el agente para administrar remotamente el equipo?
1. ¿Se puede controlar la sesión del usuario a distancia?
1. ¿Se pueden sincronizar los documentos del usuario con un almacén central?

