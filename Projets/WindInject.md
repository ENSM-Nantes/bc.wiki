**Français** · [English](WindInject-en) · [Español](WindInject-es)

# WindInject

Cette section spécifie l'application [WindInject](https://github.com/ENSM-Nantes/WindInject).
  
Cette application sert à injecter des données de vent via des fichiers GRIBs.

# Stack

- La librairie Eccodes pour parser les fichier GRIBs : https://confluence.ecmwf.int/display/ECC/Releases
- La librairie Enet pour injecter les données vers BC.

## Principe

WindInject vient lire le fichier GRIB correspondant à une météo pour une zone de navigation donnée.
  
Le logiciel Bridge-Command envoi sa position via le message "OS" (voir la section [Archi réseau](ArchNetBC) pour plus d'info) à WindInject qui lui retourne via le message "WI" les données de vent correspondants à cette position.

## Schéma

<img src="images/projets/diagwi.drawio.png" width="600">
