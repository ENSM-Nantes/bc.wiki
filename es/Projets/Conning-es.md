[Français](Conning) · [English](Conning-en) · **Español**

# Web-App Conning-SOMOS

Esta sección especifica la web-app [Conning-SOMOS](https://github.com/ENSM-Nantes/Conning).
  
Esta aplicación muestra los datos de navegación.

# Datos de navegación

Se muestran los siguientes datos de navegación:

- Posición en lat/lon
- Velocidad de avance del buque
- Velocidad lateral del buque
- Rumbo verdadero y rumbo magnético
- Profundidad
- Carga del/de los motor(es)
- Velocidad de rotación a la salida del eje del/de los motor(es)
- Carga de la(s) hélice(s) de proa
- Ángulo del/de los timón(es)
- Velocidad y dirección del viento verdadero
- Velocidad y dirección del viento aparente
- Rate of turn
- Ángulo de balance/escora

# Arquitectura

Conning-SOMOS es una web-app basada en un servidor NMEA, web-sockets y los componentes gráficos de [OpenBridge](https://www.openbridge.no).

### Stack

- HTML
- Node.js
- Vite
- npm

### Esquema

<img src="images/projets/diag_conning.png" width="600">

### Aspecto

Aspecto actual (agosto de 2026):
<img src="images/projets/conning_op6.1.png" width="600">
