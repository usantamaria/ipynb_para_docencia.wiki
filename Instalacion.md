Cómo instalar en Linux
=======================
TO DO!

Cómo instalar en MacOs
=======================
THREE DO!


Cómo instalar en Windows
=========================
 1- Para comenzar necesitamos la Instalación de Anaconda. Anaconda es un paquete disponible para Windows, MacOS y Linux cuya principal ventaja frente a otras posibilidades es que posee una distribución disponible en Python 3. Anaconda contiene todos los paquetes y librerías necesarias para la manipulación y gráfica de datos: matplotlib, numpy, scipy, pandas y muchos más. Para ver una lista completa con los contenidos disponibles visitar: [Lista paquetes](http://docs.continuum.io/anaconda/pkg-docs), adicionalmente en el siguiente (disponible en inglés) se encuentra una pequeña guía de **Anaconda** : [Quick Start](https://www.continuum.io/sites/default/files/Anaconda-Quickstart.pdf).
    Una vez instalado, debemos actualizar el paquete. Para ello ejecutar en la linea de comandos:

```bash
$ conda update conda
$ conda update anaconda
```

   2- Una vez instalado Anaconda necesitamos la instalación de Jupyter. Jupyter es un proyecto nacido en el año 2014 que busca ser una plataforma de apoyo interactiva para la computación científica a través de todos los lenguajes de programación. En este momento se encuentra disponible entre otros Python y R. A continuación, en el siguiente link se puede encontrar toda la documentación necesaria, entre ella su sencilla instalación: [Documentación Jupyter](http://jupyter.readthedocs.org/en/latest/index.html).

   Con los dos paquetes anteriores ya podemos comenzar a trabajar y descubrir el mundo de IPython Notebooks!. Para su utilización te invitamos a revisar la página siguiente donde encontrarás la documentación básica necesaria.


#REORDENAR TEXTO#
###Instalar Jupyter Notebook y Python:

Uno de los requisitos para instalar Jupyter Notebbok y su funcionamiento, es contar previamente con alguna versión de Python instalada.

En caso de no tener Python,se recomienda instalar Anaconda, el cual consiste en un distribuidor que instala en forma secuencial Python,
Jupyter Notebook y otros paquetes usados para computación cientifica. Es posible acceder a las instrucciones a traves del siguiente link:

https://www.continuum.io/downloads

En él veremos los procedimientos para instalar Anaconda en 3 casos, según el sistema operativo usado:

 * Windows
 * Mac OS-X
 * Linux

En primer lugar se debe descargar el paquete para instalar Anaconda, el cual presenta 2 opciones según la versión de Python que se
desee instalar:

*versión Python 2.7
*versión Python 3.5

Una vez realizado lo anterior en la términal se debe copiar la siguiente insturcción, según el sistema operativo:

* Windows:  hacer doble-click en el archivo.exe descargado y seguir las instrucciones
* Mac OS-X: hacer doble.click en el archivo.pkg descargado y seguir las instrucciones
* Linux:    copiar en la términal los siguientes comandos:

              -bash Anaconda2-2.5.0-Linux-x86_64.sh (versión Python 2.7)
              -bash Anaconda3-2.5.0-Linux-x86_64.sh (versión Python 3.5)

              (el comando bash debe ir independiente si la términal trabaja con Bash-Shell)

Otro punto a tener en cuenta es si se desea instalar la versión de 32-bit o 64-bit, que depenederá de las características del equipo.
Una forma alternativa de realizar lo anterior (para usuarios de Linux) es la siguiente:

* instalar pip mediante el siguiente comando en la términal:

  -sudo apt-git install pip
  -sudo apt-get install build-essential python-dev

   (pip es un sistema de gestión usado para instalar y administrar paquetes de softwares escritos en Python)

* ya hecho lo anterior, pip nos permitirá instalar los paquetes necesarios para Jupyter Notebook:

  -pip install upgrade
  -pip install jupyter
