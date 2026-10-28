**Français** · [English](Conning-en) · [Español](Conning-es)

# Web-App Conning-SOMOS

Cette section spécifie la web-app [Conning-SOMOS](https://github.com/ENSM-Nantes/Conning).
  
Cette application sert à afficher les données de navigation.

# Données de navigation

Les données de navigation affichées sont les suivantes : 

- Position en lat/lon
- Vitesse d'avancement du navire
- Vitesse latérales du navires
- Cap vrai et cap magnétique
- Profondeur
- Charge du/des moteur(s)
- Vitesse de rotation en sortie d'arbre du/des moteurs
- Charge du/des propulseurs d'étraves
- Angle du/des safran(s)
- Vitesse et direction du vent vrai
- Vitesse et direction du vent apparent
- Rate of turn
- Angle de roulis/gite

# Architecture

Conning-SOMOS est une web-app basé sur un serveur NMEA, des web-sockets et les composants graphiques d'[OpenBridge](https://www.openbridge.no).

### Stack

- HTML
- Node.js
- Vite
- npm

### Schéma

<img src="images/projets/diag_conning.png" width="600">

### Rendu

Le rendu actuel (aout 2026) : 
<img src="images/projets/conning_op6.1.png" width="600">
