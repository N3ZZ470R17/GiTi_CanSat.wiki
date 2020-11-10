# **Introducción**
**Plataforma de monitoreo remoto de Cansat con herramientas de uso libre** es una plataforma portátil, cuyo objetivo principal es monitorear datos estadísticos que arrojan los sensores del pico satélite (_CanSat en inglés_) GITI de un proyecto de investigación (_semillero_) de la Fundación de Educación Superior San José donde se visualizan datos recolectados del mismo, recogiendo información como altura, coordenadas GPS, presión atmosférica, temperatura, del clima donde éste se lanzó, y así mismo la plataforma debe permitir consultar los datos almacenados al usuario mediante gráficas y números con el aplicativo de escritorio.

***

# **Objetivos**
* _Realizar una descripción detallada sobre el funcionamiento y uso de los distintos componentes del software de escritorio._
* _Guiar al usuario en los diferentes elementos del software de escritorio, y así apoyarlo en cualquier duda sobre la utilización de la misma._

***

# **Requerimentos del sistema**
El software requiere de los siguientes programas para lograr su ejecución:
## **Sistema Operativo:** 
* _Cualquiera que Python sea compatible. (Windows, MacOS, Linux)_
## **Software:**
* Python 3.x: Disponible en Windows ([Chocolatey](https://chocolatey.org/install), [python.org](https://www.python.org/downloads/)), MacOS, Linux (_ver en su respectiva wiki_).
* * tkinter: Disponible en Python.
* * matpotlib: Disponible en Python a través de PIP.
* Servidor **SQL**: _MariaDB_ o _MySQL_ para la base de datos.

***

# Guía de uso
Ya con los requisitos resueltos, la instalación consta de descargar el repositorio a cualquier carpeta de la estación terrena donde se va a trabajar y ejecutar en Python así (_ya con el atributo de ejecución añadido_): `python Principal.py`
> Para evitar errores en la conexión de base de datos, es necesario crearlo desde la shell de MySQL o en el entorno web (_**phpMyAdmin**_) 