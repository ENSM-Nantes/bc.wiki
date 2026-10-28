[Français](WindInject) · [English](WindInject-en) · **Español**

# WindInject

Esta sección especifica la aplicación [WindInject](https://github.com/ENSM-Nantes/WindInject).
  
Esta aplicación inyecta datos de viento a partir de archivos GRIB.

# Stack

- La librería Eccodes para analizar los archivos GRIB: https://confluence.ecmwf.int/display/ECC/Releases
- La librería Enet para inyectar los datos en BC.

## Principio

WindInject lee el archivo GRIB que corresponde a la meteorología de una zona de navegación determinada.
  
Bridge-Command envía su posición a WindInject mediante el mensaje "OS" (ver la sección [Arquitectura de red](ArchNetBC-es) para más información), y WindInject le devuelve mediante el mensaje "WI" los datos de viento correspondientes a esa posición.

## Esquema

<img src="images/projets/diagwi.drawio.png" width="600">
