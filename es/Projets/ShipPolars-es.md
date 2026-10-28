[Français](ShipPolars) · [English](ShipPolars-en) · **Español**

# ShipPolars

Esta sección especifica la aplicación [ShipPolars](https://github.com/ENSM-Nantes/ShipPolars).
  
Esta aplicación muestra en tiempo real la fuerza vélica generada por el aparejo.

# Stack

- GTK4 para la interfaz gráfica
- La librería NetCdf para el análisis de los archivos matriciales ".nc": https://www.unidata.ucar.edu/software/netcdf
- La librería Enet para recibir la información procedente de BC

## Principio

ShipPolars carga una polar en formato ".nc" generada por la herramienta https://www.shiplify.io y la envía a *viewC* para que Bridge-Command pueda extraer de ella los datos de viento.
  
Bridge-Command envía la información de viento a ShipPolars mediante el mensaje "OS" (ver la sección [Arquitectura de red](ArchNetBC-es) para más información), para mostrar dinámicamente sobre la polar la fuerza generada.

## Esquema

<img src="images/projets/diagpolarmanage.drawio.png" width="600">

## Polar Injection

La pestaña Polar Injection envía la polar a *viewC*.
  
Aspecto actual (agosto de 2026):

<img src="images/projets/capture_d_ecran_2026-07-15_142129.png" width="600">

## Polar Reader

La pestaña Polar Reader muestra en tiempo real la fuerza generada por el sistema vélico.
  
Aspecto actual (agosto de 2026):

<img src="images/projets/capture_d_ecran_2026-07-15_141806.png" width="600">

## Sail management

La pestaña Sail management controla el sistema vélico del que está equipado el buque.
  
Aspecto actual (agosto de 2026):

<img src="images/projets/capture_d_ecran_2026-07-15_142031.png" width="600">
