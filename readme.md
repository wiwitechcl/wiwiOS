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

## Descarga e Instalacion

Desde la pestaña de *Releases* se deben descargar las dos partes correspondientes a la imagen ISO, unirlas y verificar su integridad con la firma SHA256 proporcionada (SHA256SUMS)

En Linux seria asi:

    cat wiwiOS-0.2.2-rc1-x86_64.iso.*.part > wiwiOS-0.2.2-rc1-x86_64.iso

Una vez construido verificamos la integridad usando los checksums:

    sha256sum -c SHA256SUMS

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
