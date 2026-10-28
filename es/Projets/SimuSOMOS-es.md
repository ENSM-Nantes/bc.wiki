[Français](SimuSOMOS) · [English](SimuSOMOS-en) · **Español**

# Simulador SOMOS

Esta sección describe el simulador de navegación SOMOS ubicado en las instalaciones de la ENSM-Nantes.

## Hardware

A continuación, la lista del hardware necesario para el funcionamiento del simulador:

### Pantallas de 55"

La simulación principal se muestra en 3 pantallas de 55" de la marca Iiyama. Las 3 pantallas están en el mismo plano vertical, con un ligero ángulo en las 2 pantallas laterales.

### Pantallas de 24"

- Una pantalla llamada de "Conning" se sitúa encima de las 3 pantallas de simulación para mostrar los datos de la simulación en curso.
- En el mismo plano vertical, debajo de las 3 pantallas de 55":
  - Una pantalla táctil de cartografía a la izquierda
  - Una pantalla táctil dedicada a la propulsión vélica en el centro
  - Una pantalla táctil que muestra el radar de la embarcación a la derecha
- Una pantalla para el puesto del instructor
- Una pantalla para un puesto VDR

### Raspberry-pi

Ocho microordenadores Raspberry-pi 5 (RPI5) de 8 GB se usan detrás de cada pantalla para mostrar la simulación.

### Arduino

Una placa Arduino Leonardo lee los datos analógicos y los convierte para las RPI5.

### Switch de red

Un switch de red Cisco de 32 puertos asegura la comunicación entre todas las RPI5.

### Timón

Un timón potenciométrico de la marca Transas permite gobernar el barco.

### Palancas de gas

2 palancas de gas potenciométricas (babor y estribor) de la marca ??? controlan la propulsión del barco.

### Teclado + trackball

Además de la pantalla táctil, la pantalla de cartografía dispone de un teclado/trackball marino de la marca Transas.

## Esquema del sistema

<img src="images/projets/schema-bloc-simu.png" width="600">

## Foto actual

Una vista del simulador (julio de 2026):

<img src="images/projets/simu-complet.jpeg" width="600">

## Software

A continuación, la lista del software y los sistemas operativos usados para el funcionamiento del simulador:

### RPI OS

[RaspBerry-Pi OS](https://www.raspberrypi.com/software/operating-systems) está instalado en *viewC*, *viewL*, *viewR*, *polars*, *openplotter*, *conning*, *radar*, *vdr* y *controls*

### Bridge-Command

El software Bridge-Command (BC) realiza la simulación de navegación; para más información sobre BC ver [Arquitectura de Bridge-Command](ArchBC-es). Se ejecuta en *viewC*, *viewL*, *viewR*, *radar* y *controls*

### OpenPlotter

El sistema operativo [OpenPlotter](https://openmarine.net/openplotter) (basado en RPI-OS) se usa para mostrar la cartografía. La aplicación de cartografía utilizada es [OpenCPN](https://opencpn.org). Esta distribución está instalada en *openplotter*

### SOMOS-Conning

La aplicación web [SOMOS-Conning](https://github.com/ENSM-Nantes/Conning) muestra los datos de la simulación en curso. Se apoya en particular en los componentes gráficos desarrollados por [OpenBridge](https://www.openbridge.no). Se ejecuta en *conning*.

### ShipPolars

La aplicación [ShipPolars](https://github.com/ENSM-Nantes/ShipPolars) se usa para gestionar los equipos vélicos y también para visualizar las polares propias de cada buque. Se ejecuta en *polars*.

### WindInject

La aplicación [WindInject](https://github.com/ENSM-Nantes/WindInject) inyecta datos de viento a partir de archivos GRIB. Se ejecuta en *controls*.

### ShipEditor

La aplicación [ShipEditor](https://github.com/ENSM-Nantes/ShipEditor) permite editar las características físicas y dimensionales de un buque. Esta aplicación forma parte ahora de BC-SOMOS, por lo que puede ejecutarse en cualquier lugar donde esté instalado BC-SOMOS.
