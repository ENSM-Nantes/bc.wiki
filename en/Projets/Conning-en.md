[Français](Conning) · **English** · [Español](Conning-es)

# Conning-SOMOS web-app

This section specifies the [Conning-SOMOS](https://github.com/ENSM-Nantes/Conning) web-app.
  
This application displays navigation data.

# Navigation data

The following navigation data is displayed:

- Position in lat/lon
- Ship's forward speed
- Ship's lateral speed
- True heading and magnetic heading
- Depth
- Engine load(s)
- Shaft output rotation speed of the engine(s)
- Bow thruster load(s)
- Rudder angle(s)
- True wind speed and direction
- Apparent wind speed and direction
- Rate of turn
- Roll/heel angle

# Architecture

Conning-SOMOS is a web-app built on an NMEA server, web-sockets and the graphical components of [OpenBridge](https://www.openbridge.no).

### Stack

- HTML
- Node.js
- Vite
- npm

### Diagram

<img src="images/projets/diag_conning.png" width="600">

### Screenshot

Current look (August 2026):
<img src="images/projets/conning_op6.1.png" width="600">
