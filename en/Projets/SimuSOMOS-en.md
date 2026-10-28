[Français](SimuSOMOS) · **English** · [Español](SimuSOMOS-es)

# SOMOS simulator

This section describes the SOMOS navigation simulator located on the ENSM-Nantes premises.

## Hardware

Below is the list of hardware needed to run the simulator:

### 55" screens

The main simulation is shown on three 55" Iiyama screens. The three screens sit on the same vertical plane, with the two side screens slightly angled.

### 24" screens

- A "Conning" screen sits above the three simulation screens to display the data of the running simulation.
- On the same vertical plane, below the three 55" screens:
  - A touchscreen for charts on the left
  - A touchscreen dedicated to sail propulsion in the centre
  - A touchscreen showing the vessel's radar on the right
- A screen for the instructor station
- A screen for a VDR station

### Raspberry-pi

Eight Raspberry-pi 5 (RPI5) 8 GB micro-computers are used behind each screen to display the simulation.

### Arduino

An Arduino Leonardo board reads the analogue inputs and converts them for the RPI5s.

### Network switch

A 32-port Cisco network switch handles communication between all the RPI5s.

### Helm

A Transas potentiometric helm is used to steer the ship.

### Throttles

Two potentiometric throttles (port and starboard) from brand ??? are used to drive the ship's propulsion.

### Keyboard + trackball

Besides its touchscreen, the chart screen has a Transas marine keyboard/trackball.

## System diagram

<img src="images/projets/schema-bloc-simu.png" width="600">

## Current photo

A view of the simulator (July 2026):

<img src="images/projets/simu-complet.jpeg" width="600">

## Software

Below is the list of software and operating systems used to run the simulator:

### RPI OS

[RaspBerry-Pi OS](https://www.raspberrypi.com/software/operating-systems) is flashed on *viewC*, *viewL*, *viewR*, *polars*, *openplotter*, *conning*, *radar*, *vdr* and *controls*

### Bridge-Command

Bridge-Command (BC) runs the navigation simulation; for more on BC see [Bridge-Command architecture](ArchBC-en). It runs on *viewC*, *viewL*, *viewR*, *radar* and *controls*

### OpenPlotter

The [OpenPlotter](https://openmarine.net/openplotter) OS (based on RPI-OS) is used to display the charts. The charting application is [OpenCPN](https://opencpn.org). This distribution is installed on *openplotter*

### SOMOS-Conning

The [SOMOS-Conning](https://github.com/ENSM-Nantes/Conning) web application displays the data of the running simulation. It relies in particular on the graphical components developed by [OpenBridge](https://www.openbridge.no). It runs on *conning*.

### ShipPolars

The [ShipPolars](https://github.com/ENSM-Nantes/ShipPolars) application is used to manage the sail equipment, and also to view each ship's own polars. It runs on *polars*.

### WindInject

The [WindInject](https://github.com/ENSM-Nantes/WindInject) application injects wind data from GRIB files. It runs on *controls*.

### ShipEditor

The [ShipEditor](https://github.com/ENSM-Nantes/ShipEditor) application edits a ship's physical characteristics and dimensions. It is now part of BC-SOMOS, so it can run anywhere BC-SOMOS is installed.
