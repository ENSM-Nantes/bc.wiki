[Français](WindInject) · **English** · [Español](WindInject-es)

# WindInject

This section specifies the [WindInject](https://github.com/ENSM-Nantes/WindInject) application.
  
This application injects wind data from GRIB files.

# Stack

- The Eccodes library for parsing GRIB files: https://confluence.ecmwf.int/display/ECC/Releases
- The Enet library for injecting the data into BC.

## Principle

WindInject reads the GRIB file holding the weather for a given navigation area.
  
Bridge-Command sends its position to WindInject through the "OS" message (see the [Network architecture](ArchNetBC-en) section for more information), and WindInject replies with the wind data for that position through the "WI" message.

## Diagram

<img src="images/projets/diagwi.drawio.png" width="600">
