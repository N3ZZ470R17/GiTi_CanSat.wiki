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
* * tkinter: Incluido en Python (Disponible a través de PIP).
* * matpotlib: Disponible en Python a través de PIP.
* * numpy: Disponible en Python a través de PIP.
* Servidor **SQL**: _MariaDB_ o _MySQL_ para la base de datos.

***

# Guía de uso
Ya con los requisitos resueltos, la instalación consta de descargar el repositorio a cualquier carpeta de la estación terrena donde se va a trabajar y ejecutar en Python así (_ya con el atributo de ejecución añadido_): `python Principal.py`
> Para evitar errores en la conexión de base de datos, es necesario crearlo desde la shell de MySQL o en el entorno web (_**phpMyAdmin**_) con los datos que se encuentran (o modifiquen) en `CapturaDB.py`.

***

## Primer vistazo a la interfaz gráfica
Al ejecutar `Principal.py` se abrirá la siguiente interfaz gráfica:

![Ventana Principal: https://imgur.com/XkhB3RN](https://i.imgur.com/XkhB3RN.png)

_Captura No. 1: Ventana Principal_

En donde se ofrece las opciones de:
1. `Aceleraciones`
2. `Presión`
3. `Humedad`
4. `Temperatura`

### GUI de _Aceleraciones_
Al hacer clic en **Aceleraciones** abre la siguiente ventana con la siguiente información:

![Ventana Aceleraciones: https://imgur.com/C6hfLFC](https://i.imgur.com/C6hfLFC.png)

_Captura No. 2: Ventana Aceleraciones_

> _Nuevamente con 4 opciones correspondientes a sus ejes **x, y, z** y la aceleración **total**._

***

### Vista general en la muestra de captura de datos 
Cada una de ellas mostrará de la siguiente forma la información:

* `TIPO_DE_DATO`: El ítem que seleccionó en la ventana anterior. + `VALOR_DATO`: El dato que arrojó el sensor del ítem seleccionado anteriormente con su respectiva unidad de medida.
> _En el caso de `ACELERACIÓN` es de metros sobre segundo al cuadrado (`m/s^2`)._
> _En el caso de `HUMEDAD` se realiza con porcentaje (`%`)._
> _En el caso de `PRESIÓN` es de Pascales (`Pa`)._
> _En el caso de ^TEMPERATURA` es de grados Celsius (`°C`)._
* Gráfica de `TIPO_DE_DATO` VS `TIEMPO` en tiempo real.
* `VALOR_LATITUD`: Coordenada arrojada por el sensor GPS del pico satélite.
* `VALOR_LONGITUD`: Coordenada arrojada por el sensor GPS del pico satélite.
* `VALOR_ALTURA`: Valor de la altura donde se encuentra el pico satélite (arrojado por el sensor del mismo) medido en _metros_ (_m_).

### Vista previa de capturas de la muestra de datos
Aquí solo se anexará cada captura de la muestra de datos de cada sensor.

* Aceleración en eje X:

![AcelX: https://imgur.com/4VfXubd](https://i.imgur.com/4VfXubd.png)

_Captura No. 3: Aceleración en eje X - Datos estadísticos_

* Aceleración en eje Y: 

![AcelY: https://imgur.com/WtRhIEL](https://i.imgur.com/WtRhIEL.png)

_Captura No. 4: Aceleración en eje Y - Datos estadísticos_

* Aceleración en eje Z: 

![AcelZ: https://imgur.com/EQnM2bd](https://i.imgur.com/EQnM2bd.png)

_Captura No. 5: Aceleración en eje Z - Datos estadísticos_

* Aceleración Total:

![AcelTotal: https://imgur.com/mFs9WP0](https://i.imgur.com/mFs9WP0.png)

_Captura No. 6: Aceleración Total - Datos estadísticos_

* Humedad:

![Humedad: https://imgur.com/PjakztC](https://i.imgur.com/PjakztC.png)

_Captura No. 7: Humedad - Datos estadísticos_

* Presión:

![Presión: https://imgur.com/989a4K2](https://i.imgur.com/989a4K2.png)

_Captura No. 8: Presión - Datos estadísticos_

* Temperatura:

![Temperatura: https://imgur.com/AC7ScXh](https://i.imgur.com/AC7ScXh.png)

_Captura No. 9: Temperatura - Datos estadísticos_

