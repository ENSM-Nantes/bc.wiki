**Français** · [English](ArchNetBC-en) · [Español](ArchNetBC-es)

# Architecture réseau du simulateur

Cette section définit l'architecture réseau qui régit le simulateur SOMOS.

# Protocole/Librairie

La librairie utilisée dans BridgeCommand (BC) est Enet(http://enet.bespin.org/) sur UDP.

# Flux

Chaque entité logiciel au sein du simulateur est un client qui communique vers un seul et unique server : *bridgecommand-es*. Chaque message possède une entête qui lui est propre, voir la table ci-dessous :

| Emmeteur | Entête | Description | Consommateur |
|---|---|---|---|
| Map Controller (*bridgecommand-mc*) | "MC" | Message permettant d'influer sur certains paramêtre de la simulation (position du bateau, météo,...) | Bridge-Command principal (*bridgecommand-bc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "BC" | Message contenant les infos principales du bateau (position, vitesse, cap,...) | Bridge-Command secondaire (*bridgecommand-bc*) et Map Controller (*bridgecommand-mc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "SD" | Message permettant de mettre fin à la simulation | Bridge-Command secondaire (*bridgecommand-bc*) et Map Controller (*bridgecommand-mc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "SCN" | Message définissant le scenario initial qui sera chargé (map, autres bateaux, coordonées GPS,...) | Bridge-Command secondaire (*bridgecommand-bc*), Bridge-Command principal en mode MultiJoueur uniquement(*bridgecommand-bc*) et Map Controller (*bridgecommand-mc*) |
| Bridge-Command principal en mode MultiJoueur uniquement (*bridgecommand-bc*) | "MPF" | Message contenant les infos minimalistes du bateau (position, vitesse, cap et RoT) | Bridge-Command MultiJoueur Hub (*bridgecommand-mh*) |
| Bridge-Command MultiJoueur Hub (*bridgecommand-mh*) | "MH" | Message contenant les infos minimalistes du bateau (position, vitesse, cap et RoT) | Bridge-Command principal en mode MultiJoueur uniquement (*bridgecommand-bc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "OS" | Message contenant des infos minimalistes du bateau (position, vitesse, cap et météo) | *WindInject* (utilitaire permettant d'injecter une grille de vent) ou *PolarManagement* (permet de lire la puissance générée par un système vélique) |
| *WindInject* (utilitaire permettant d'injecter une grille de vent) | "WI" | Message contenant uniquement une valeur de vent vrai | Bridge-Command secondaire (*bridgecommand-bc*) et Map Controller (*bridgecommand-mc*) |

# Diagramme

On peut représenter schématiquement les communications comme sur l'exemple suivant : 

<img src="images/projets/enet_schema_1_.png" width="600">

# Interface

Cette section renseignera chaque champs des messages indiqué dans le tableau de la section [#Flux](#flux).

## Message MC

L'intégralité du message est formaté au format ASCII, chaque champ est séparé par une virgule "," et le caractère de fin de message est un dièse "#"

### Modifier le "leg" d'un bateau

| Entête | Champs | Description |
|---|---|---|
| "MC" | "CL" | Change Leg |
| "MC" | ship | numéro du bateau |
| "MC" | leg | numéro du leg |
| "MC" | legCourse | cap du bateau |
| "MC" | legSpeed | vitesse du bateau |
| "MC" | legDistance | distance du leg |

*Exemple : MCCL,1,2,90,12,10#*

### Supprimer le "leg" d'un bateau

| Entête | Champs | Description |
|---|---|---|
| "MC" | "DL" | Delete Leg |
| "MC" | ship | numéro du bateau |
| "MC" | leg | numéro du leg |

*Exemple : MCDL,1,2#*

### Ajout d'un "leg" à un bateau

| Entête | Champs | Description |
|---|---|---|
| "MC" | "AL" | Add Leg |
| "MC" | ship | numéro du bateau |
| "MC" | leg | numéro du leg |
| "MC" | legCourse | cap du bateau |
| "MC" | legSpeed | vitesse du bateau |
| "MC" | legDistance | distance du leg |

*Exemple : MCAL,1,2,90,12,10#*

### Changer la position d'un bateau

| Entête | Champs | Description |
|---|---|---|
| "MC" | "RS" | Replace Ship |
| "MC" | ship | numéro du bateau |
| "MC" | posX | position en X du bateau |
| "MC" | posY | position en Y du bateau |

*Exemple : MCRS,1,100,200#*

### Modifier le MMSI d'un bateau

| Entête | Champs | Description |
|---|---|---|
| "MC" | "MM" | Modify Mmsi |
| "MC" | ship | numéro du bateau |
| "MC" | mmsi | Numéro MMSI |

*Exemple : MCMM,1,123456789#*

### Signaler un homme à la mer

| Entête | Champs | Description |
|---|---|---|
| "MC" | "MO" | Man Overboard |
| "MC" | mob | 1 : homme à la mer <br>-1 : homme récupéré |

*Exemple : MCMO,-1#*

### Mettre en défaut/Réparer la pompe du rudder

| Entête | Champs | Description |
|---|---|---|
| "MC" | "RW" | Rudder Working |
| "MC" | rudder | numéro de la pompe (1 ou 2) |
| "MC" | state | état de la pompe (0:défaillance/1:fonctionnel) |

*Exemple : MCRW,2,0#*

### Mettre en défaut/Réparer le retour de position rudder

| Entête | Champs | Description |
|---|---|---|
| "MC" | "RF" | Rudder Followup |
| "MC" | state | état du followup (0:défaillance/1:fonctionnel) |

*Exemple : MCRF,0#*

### Modifier la météo

| Entête | Champs | Description |
|---|---|---|
| "MC" | "SW" | Set Weather |
| "MC" | weather | Niveau de vagues (entre 0 et 1) |
| "MC" | rain | Intensité de la pluie (entre 0 et 1) |
| "MC" | visibility | Visibilité (entre 0 et 1) |
| "MC" | windDirection | Direction du vent vrai (entre 0 et 360°) |
| "MC" | windSpeed | Vitesse du vent vrai (entre 0 et 50 knts) |
| "MC" | streamDirection | Direction des vagues |
| "MC" | streamSpeed | Vitesse des vagues |
| "MC" | streamOverride | ??? (0 ou 1) |

 

*Exemple : MCSW,0,0,1,90,25,20,2,0#*

## Message BC

L'intégralité du message est formaté au format ASCII, chaque champ est séparé par une virgule "," (sauf pour les legs ou ça sera ":") et chaque bloc de message par un dièse "#"

### Informations de la simulation en cours

| Entête | Champs | Description | Bloc |
|---|---|---|---|
| "BC" | timeStamp | Date courante (en sec POSIX) | Bloc "TimeStamp" |
| "BC" | timeOffset | Date du jour du scénario (en sec POSIX) | Bloc "TimeStamp" |
| "BC" | timeDelta | Temps écoulé depuis le début du jour du scénario (en sec) | Bloc "TimeStamp" |
| "BC" | accel | Coefficient d'accélération du temps | Bloc "TimeStamp" |
| "BC" | "#" | Fin du bloc "Time" | Bloc "TimeStamp" |
| "BC" | posX | position en X du bateau | Bloc "ShipInfos" |
| "BC" | posY | position en Y du bateau | Bloc "ShipInfos" |
| "BC" | heading | Cap du bateau | Bloc "ShipInfos" |
| "BC" | rot | Rate of Turn | Bloc "ShipInfos" |
| "BC" | pitch | Tangage du bateau | Bloc "ShipInfos" |
| "BC" | roll | Roulis du bateau | Bloc "ShipInfos" |
| "BC" | sog | Vitesse sur terre | Bloc "ShipInfos" |
| "BC" | cog | Cap sur terre | Bloc "ShipInfos" |
| "BC" | rudder | Angle du rudder | Bloc "ShipInfos" |
| "BC" | wheel | Consigne du rudder | Bloc "ShipInfos" |
| "BC" | portRPM | Vitesse de rotation du moteur babord | Bloc "ShipInfos" |
| "BC" | stbdRPM | Vitesse de rotation du moteur tribord | Bloc "ShipInfos" |
| "BC" | "#" | Fin du bloc "ShipInfos" | Bloc "ShipInfos" |
| "BC" | otherships | Nombre d'autres bateau | Bloc "Number" |
| "BC" | otherbuoys | Nombre de de bouées | Bloc "Number" |
| "BC" | mobVisible | Aficher le mob ? (0 ou 1) | Bloc "Number" |
| "BC" | nLines | Nombre de lignes | Bloc "Number" |
| "BC" | "#" | Fin du bloc "Number" | Bloc "Number" |
| "BC" | posX | position en X du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | posY | position en Y du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | heading | Cap du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | speed | Vitesse du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | "0" | Vide | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | "0" | Vide | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | mmsi | Numéro MMSI | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | legs | Nombre de legs du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "BC" | legCourse | cap du bateau | Bloc "legs"<br>Répété autant de fois qu'il y a de leg |
| "BC" | legSpeed | vitesse du bateau | Bloc "legs"<br>Répété autant de fois qu'il y a de leg |
| "BC" | legDistance | distance du leg | Bloc "legs"<br>Répété autant de fois qu'il y a de leg |
| "BC" | "/" | Séparateur de fin de leg | Bloc "legs"<br>Répété autant de fois qu'il y a de leg |
| "BC" | "!" | Séparateur de fin d'other ships | Bloc "legs"<br>Répété autant de fois qu'il y a de leg |
| "BC" | "#" | Fin du bloc "Other Ships" |  |
| "BC" | posX | position en X de la bouée | Bloc "Buoys"<br>Répété autant de fois qu'il y a de bouée |
| "BC" | posY | position en Y de la bouée | Bloc "Buoys"<br>Répété autant de fois qu'il y a de bouée |
| "BC" | "!" | Séparateur de fin de bouée | Bloc "Buoys"<br>Répété autant de fois qu'il y a de bouée |
| "BC" | "#" | Fin du bloc "Buoys" |  |
| "BC" | mobX | position en X du mob | Bloc "MOB" |
| "BC" | mobY | position en Y du mob | Bloc "MOB" |
| "BC" | "#" | Fin du bloc "MOB" | Bloc "MOB" |
| "BC" | loop | Compteur de boucle du thread principal | Bloc "Loop" |
| "BC" | "#" | Fin du bloc "Loop" | Bloc "Loop" |
| "BC" | weather | Niveau de vagues (entre 0 et 1) | Bloc "Weather" |
| "BC" | visibility | Visibilité (entre 0 et 1) | Bloc "Weather" |
| "BC" | windDirection | Direction du vent vrai (entre 0 et 360°) | Bloc "Weather" |
| "BC" | rain | Intensité de la pluie (entre 0 et 1) | Bloc "Weather" |
| "BC" | windSpeed | Vitesse du vent vrai (entre 0 et 50 knts) | Bloc "Weather" |
| "BC" | streamDirection | Direction des vagues | Bloc "Weather" |
| "BC" | streamSpeed | Vitesse des vagues | Bloc "Weather" |
| "BC" | streamOverride | ??? (0 ou 1) | Bloc "Weather" |
| "BC" | "#" | Fin du bloc "Weather" | Bloc "Weather" |
| "BC" | "0" | Vide | Bloc vide |
| "BC" | "0" | Vide | Bloc vide |
| "BC" | "0" | Vide | Bloc vide |
| "BC" | "#" | Fin du bloc vide | Bloc vide |
| "BC" | view | Numéro de la vue caméra | Bloc "Camera View" |
| "BC" | "#" | Fin du bloc "Camera View" | Bloc "Camera View" |
| "BC" | "0" | Vide | Bloc vide |
| "BC" | "#" | Fin du bloc vide | Bloc vide |
| "BC" | lineStartX | Position du début en X de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineStartY | Position du début en Y de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineStartZ | Position du début en Z de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineEndX | Position de fin en X de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineEndY | Position de fin en Y de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineEndZ | Position de fin en Z de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineStartType | Type de la ligne (début) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineEndType | Type de la ligne (fin) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineStartID | ID de la ligne (début) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineEndID | ID de la ligne (fin) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineLength | Longueur de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineStrain | Tension de rupture de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | lineTension | Tension de rupture de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | shipMass | Masse du bateau | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | keepSlack | ??? (0 ou 1) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | heaveIn | ??? (0 ou 1) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | "!" | Séparateur de fin de ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "BC" | "#" | Fin du bloc "Lines" |  |
| "BC" | wheel | Consigne du rudder | Bloc "Controls" |
| "BC" | rudder | Position du rudder | Bloc "Controls" |
| "BC" | portEngine | puissance du moteur babord | Bloc "Controls" |
| "BC" | stbdEngine | puissance du moteur tribord | Bloc "Controls" |
| "BC" | portAngSchottel | angle du schottel babord | Bloc "Controls" |
| "BC" | stbdAngSchottel | angle du schottel tribord | Bloc "Controls" |
| "BC" | portThrustSchottel | puissance du schottel babord | Bloc "Controls" |
| "BC" | stbdThrustSchottel | puissance du schottel tribord | Bloc "Controls" |
| "BC" | bowThrust | puissance du thruster avant | Bloc "Controls" |
| "BC" | sternThrust | puissance du thruster arrière | Bloc "Controls" |

## Message SD

L'intégralité du message est formaté au format ASCII

### Fermer les bridgecommand-bc secondaires

| Entête | Champs | Description |
|---|---|---|
| "SD" | "" | Envoi du signal ShutDown |

*Exemple : SD*

## Message SCN

L'intégralité du message est formaté au format ASCII, chaque champ est séparé par un dièse "#" 

### Envoyer les infos du scénario

| Entête | Champs | Description |
|---|---|---|
| "SCN" | "3" | Scenario au format 3 |
| "SCN" | scenarioName | Nom du scénario à jouer |
| "SCN" | worldName | Nom de la map |
| "SCN" | startTime | Heure de début du scénario |
| "SCN" | startDay | Jour de début du scénario |
| "SCN" | startMonth | Mois de début du scénario |
| "SCN" | startYear | Année de début du scénario |
| "SCN" | sunRise | Lever de soleil |
| "SCN" | sunSet | Coucher de soleil |
| "SCN" | weather | Niveau de vagues (entre 0 et 1) |
| "SCN" | rain | Intensité de la pluie (entre 0 et 1) |
| "SCN" | visibility | Visibilité (entre 0 et 1) |
| "SCN" | windDirection | Direction du vent vrai (entre 0 et 360°) |
| "SCN" | windSpeed | Vitesse du vent vrai (entre 0 et 50 knts) |
| "SCN" | "0" | Vide |
| "SCN" | "0" | Vide (Répété autant de fois qu'il y a de bateau dans le scénario) |

## Message MPF

L'intégralité du message est formaté au format ASCII, chaque champ est séparé par un dièse "#" sauf pour le bloc "Lines" ou ça sera ","

### Envoyer un feedback multijoueur

| Entête | Champs | Description | Bloc |
|---|---|---|---|
| "MPF" | posX | position en X du bateau | Bloc "ShipInfos" |
| "MPF" | posY | position en Y du bateau | Bloc "ShipInfos" |
| "MPF" | heading | Cap du bateau | Bloc "ShipInfos" |
| "MPF" | rot | Rate of Turn | Bloc "ShipInfos" |
| "MPF" | sog | Vitesse sur terre | Bloc "ShipInfos" |
| "MPF" | timeDelta | Temps écoulé depuis le début du jour du scénario (en sec) | Bloc "ShipInfos" |
| "MPF" | lineStartX | Position du début en X de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineStartY | Position du début en Y de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineStartZ | Position du début en Z de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineEndX | Position de fin en X de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineEndY | Position de fin en Y de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineEndZ | Position de fin en Z de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineStartType | Type de la ligne (début) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineEndType | Type de la ligne (fin) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineStartID | ID de la ligne (début) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineEndID | ID de la ligne (fin) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineLength | Longueur de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineStrain | Tension de rupture de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | lineTension | Tension de rupture de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | shipMass | Masse du bateau | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | keepSlack | ??? (0 ou 1) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | heaveIn | ??? (0 ou 1) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MPF" | "!" | Séparateur de fin de ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |

## Message MH

L'intégralité du message est formaté au format ASCII, chaque champ est séparé par une virgule "," et chaque bloc de message par un dièse "#"

### Envoyer des infos minimalistes au hub multiplayer

| Entête | Champs | Description | Bloc |
|---|---|---|---|
| "MH" | timeStamp | Date courante (en sec POSIX) | Bloc "TimeStamp" |
| "MH" | timeOffset | Date du jour du scénario (en sec POSIX) | Bloc "TimeStamp" |
| "MH" | timeDelta | Temps écoulé depuis le début du jour du scénario (en sec) | Bloc "TimeStamp" |
| "MH" | accel | Coefficient d'accélération du temps | Bloc "TimeStamp" |
| "MH" | "#" | Fin du bloc "Time" | Bloc "TimeStamp" |
| "MH" | "0" | vide | Bloc vide |
| "MH" | "#" | Fin du bloc vide | Bloc vide |
| "MH" | otherships | Nombre d'autres bateau | Bloc "Number" |
| "MH" | "0" | vide | Bloc "Number" |
| "MH" | "0" | vide | Bloc "Number" |
| "MH" | nLines | Nombre de lignes | Bloc "Number" |
| "MH" | "#" | Fin du bloc "Number" | Bloc "Number" |
| "MH" | posX | position en X du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | posY | position en Y du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | heading | Cap du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | speed | Vitesse du bateau | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | rot | Rate of Turn | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | "0" | vide | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | "0" | vide | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | "0" | vide | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | "0!" | vide | Bloc "Other Ships"<br>Répété autant de fois qu'il y a de bateau |
| "MH" | "#" | Fin du bloc "Other Ships" |  |
| "MH" | "4" | vide | Bloc 4 vide |
| "MH" | "#" | Fin du bloc 4 vide | Bloc 4 vide |
| "MH" | "5" | vide | Bloc 5 vide |
| "MH" | "#" | Fin du bloc 5 vide | Bloc 5 vide |
| "MH" | "6" | vide | Bloc 6 vide |
| "MH" | "#" | Fin du bloc 6 vide | Bloc 6 vide |
| "MH" | "7" | vide | Bloc 7 vide |
| "MH" | "#" | Fin du bloc 7 vide | Bloc 7 vide |
| "MH" | "8" | vide | Bloc 8 vide |
| "MH" | "#" | Fin du bloc 8 vide | Bloc 8 vide |
| "MH" | "9" | vide | Bloc 9 vide |
| "MH" | "#" | Fin du bloc 9 vide | Bloc 9 vide |
| "MH" | "10" | vide | Bloc 10 vide |
| "MH" | "#" | Fin du bloc 10 vide | Bloc 10 vide |
| "MH" | lineStartX | Position du début en X de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineStartY | Position du début en Y de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineStartZ | Position du début en Z de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineEndX | Position de fin en X de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineEndY | Position de fin en Y de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineEndZ | Position de fin en Z de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineStartType | Type de la ligne (début) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineEndType | Type de la ligne (fin) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineStartID | ID de la ligne (début) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineEndID | ID de la ligne (fin) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineLength | Longueur de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineStrain | Tension de rupture de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | lineTension | Tension de rupture de la ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | shipMass | Masse du bateau | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | keepSlack | ??? (0 ou 1) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | heaveIn | ??? (0 ou 1) | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | "!" | Séparateur de fin de ligne | Bloc "Lines"<br>Répété autant de fois qu'il y a de ligne |
| "MH" | "#" | Fin du bloc "Lines" |  |
| "MH" | "12" | vide | Bloc 12 vide |

## Message OS

L'intégralité du message est formaté au format ASCII, chaque champ est séparé par une virgule "," 

### Envoyer des infos minimalistes à des outils tiers (ex : PolarManagement)

| Entête | Champs | Description |
|---|---|---|
| "OS" | lat | latitude du bateau |
| "OS" | long | longitude du bateau |
| "OS" | heading | Cap du bateau |
| "OS" | rot | Rate of Turn |
| "OS" | stw | Vitesse du bateau sur l'eau |
| "OS" | twa | Direction du vent vrai (entre 0 et 360°) |
| "OS" | tws | Vitesse du vent vrai (entre 0 et 50 knts) |
| "OS" | awa | Direction du vent apparent |
| "OS" | aws | Vitesse du vent apparent |

## Message WI

L'intégralité du message est formaté au format ASCII, chaque champ est séparé par une virgule "," 

### Envoyer les infos de vent vrai

| Entête | Champs | Description |
|---|---|---|
| "WI" | twa | Direction du vent vrai (entre 0 et 360°) |
| "WI" | tws | Vitesse du vent vrai (entre 0 et 50 knts) |
