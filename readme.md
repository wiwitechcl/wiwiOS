# wiwiOS

**Distribucion basada en ArchLinux con enfoque en ciberseguridad**

wiwiOS es una distribucion/personalizacion sobre ArchLinux, que incluye su propio gestor basado en pacman (wiwiOS Manager) con principal objetivo de ser utilizado para la investigacion en ciberseguridad, pentesting, analisis de redes y adminsitracion de sistemas. 

# RELEASE

**Release actual:** 0.2.2 RC1

**Estado:** Release Candidate

**Arquitectura:** x86_64

## Uso de IA

La creacion de este proyecto SI tuvo el uso explicito de IA, tanto para agilizar el desarrollo como para realizar tareas de depuracion.

Sin perjuicio de lo anterior, el codigo generado por IA (que en realidad son scripts para construir la imagen, comprobaciones, arreglos en estructura, etc.) han sido validados por el autor.

Algunas imagenes han sido creadas con IA generativa y solo existen como placeholder.

## Requerimientos

Basicamente cualquier cosa que tenga mas de 4Gb en RAM y un procesador de x64 deberia funcionar sin problemas, a nivel de procesador se privilegia que tenga al menos 4 hilos.

## Descarga

Desde la pestaña de *Releases* se deben descargar las dos partes correspondientes a la imagen ISO, unirlas y verificar su integridad con la firma SHA256 proporcionada (SHA256SUMS)

En Linux seria asi:

    cat wiwiOS-0.2.2-rc1-x86_64.iso.*.part > wiwiOS-0.2.2-rc1-x86_64.iso

Una vez construido verificamos la integridad usando los checksums:

    sha256sum -c SHA256SUMS

Con la imagen ISO reconstruida, debe ser escrita sobre un medio apto para bootear, la imagen posee soporte tanto para MBR como EFI, en Windows se puede usar Rufus (testeado con exito), en linux la forma mas facil es usar dd.

## Instalacion

Una vez dentro del entorno de Hyprland:

ATENCION: ¡LA INSTALACION REQUIERE ACCESO A INTERNET, SE PRIVILEGIA EL ACCESO POR CABLE YA QUE LA ESTABILIDAD ES CLAVE PARA NO TENER ERRORES!

1) Presionar la combinacion SUPER+R para activar el launcher de aplicaciones (Tecla Windows + R) y seleccionar wiwiOS Install
2) Seleccionar el tipo de instalacion (guiada o avanzada)
3) En la instalacion guiada lo minimo que se requiere es:
       a) Configurar un hostname
       b) Asignarle una contraseña al usuario root
       c) Crear un usuario (con permisos de sudo)
       d) particionar el disco (se recomienda btrfs con snapshots, usando los subvolumenes propuestos por el instalador)
4) Presionar Install en el menu principal y esperar a que termine el proceso
5) Seleccionar reiniciar en el menu, retirar el medio de instalacion y bootear el sistema.

Tanto la instalacion Avanzada como el particionado requieren especial atencion de lo que se esta haciendo, el sistema funciona en entornos dual-boot siempre y cuando el usuario entienda y prepare su sistema para este tipo de instalacion, el gestor de arranque predeterminado es systemd-boot.

## Licenciamiento

Los componentes originales desarrollados para wiwiOS están destinados a ser licenciados bajo la licencia GNU GPL v3.0, sin perjuicio de sus respectivos avisos de licencia individuales.

Los paquetes y componentes de terceros conservan sus propias licencias.

El nombre y el logotipo de wiwiOS constituyen marcas comerciales o elementos de identidad de marca independientes y no están cubiertos automáticamente por la GPL.

## Disclaimer / Descargo de responsabilidad

Este software es experimental y se presenta como tal, el autor no es responsable de ningun daño que pudiese generar o derivar por su uso, de ningun tipo, el usuario al utilizar este software asume la total responsabilidad de las consecuencias que esto conlleva.

wiwiOS es un proyecto personal que esta publicado como parte de un portafolio profesional, no cuenta con ningun tipo de soporte.

A su vez, wiwiOS esta diseñado para ser utilizado bajo contextos de investigacion en ciberseguridad, educacion y administracion legitima de sistemas.

El usuario es totalmente responsable por cumplir con todas las leyes aplicadas y contar con los permisos/autorizacion para probar en sistemas que no le pertenecen.

## Por hacer

-Generar imagenes originales donde corresponda.

-Optimizar el tamaño de la imagen ISO.

-Cleanup del codigo para su publicacion


**wiwiTECH - 2026**

**Hecho en Chile con ❤️**
