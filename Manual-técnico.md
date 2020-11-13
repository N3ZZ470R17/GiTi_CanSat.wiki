# Introducción
En el contenido de este documento se encuentra el desarrollo de un sistema de software para la Propuesta de plataforma de monitoreo remoto de Cansat con herramientas de uso libre, donde se hace telemetría a variables recibidas del medio ambiente tales como temperatura, altitud, presión, humedad y ubicación que se muestran en tiempo real a través de la interfaz en tierra. 

# Objetivos
## Objetivo General
Proponer una plataforma de monitoreo para llevar a cabo procesos de telemetría por medio de herramientas de uso libre o código abierto.
## Objetivos Específicos
* Identificar los elementos de la plataforma para el monitoreo remoto mediante herramientas de búsqueda documental y bases de datos.
* Establecer la posible plataforma de monitoreo con el Cansat para recibir la información ambiental en la estación en tierra mediante el uso de las herramientas identificadas
* Sintetizar las ideas fundamentales de la estructura e infraestructura para llevar a cabo el desarrollo de la propuesta de la plataforma mediante el estudio de factibilidad de la propuesta.

# Contenido técnico
## Reglas de negocio
* Sólo el usuario puede consultar y ver en tiempo real los datos recibidos por la estación terrena del Cansat
* Los datos recolectados son graficados y actualizados en tiempo real, por ende, no se pueden modificar
* Los datos deben ser lo más precisos posible
* Los datos y gráficas mostradas en la estación terrena deben ser reales, es decir, los recolectados por el Cansat

## Plataforma de Usuario
* **Interfaces de usuario:** la interfaz con el usuario consistirá en un conjunto de ventanas con botones, campos de textos y gráficas las cuales serán visualizadas por medio de la pantalla de la estación terrena.