**Français** · [English](ArchBC-en) · [Español](ArchBC-es)

# Architecture Bridge-Command SOMOS

Cette section définit l’écosystème Bridge-Command (BC).  
Pour rappel BC est issu d'un projet open-source développé et toujours maintenu par James Packer, la documentation utilisateur est disponible sur le site officiel et est disponible ici : https://www.bridgecommand.co.uk/Documentation  
Les sections suivantes décriront plus précisément l'architecture de BC-SOMOS et les interactions entre les binaires qui définissent la suite logicielle.

## Suite logiciel BC-SOMOS

BC est une suite logiciel contenant 8 binaires: 

- bridgecommand-la
- bridgecommand-bc
- bridgecommand-mc
- bridgecommand-mh
- bridgecommand-es
- bridgecommand-ed
- bridgecommand-ini
- bridgecommand-rp
- ShipEditor

Les sections suivantes définissent un à un chaque binaire et son utilité au sein de la suite.

### bridgecommand-la

Il s'agit du binaire de lancement, c'est le menu principal permettant d’exécuter tous les autres binaires directement ou indirectement.

<img src="images/projets/bc_launcher.png" width="200">
 
### bridgecommand-bc

Il s'agit du logiciel de simulation principal, dans ce wiki il sera souvent appelé *bridgecommand principal* sur l'écran central. C'est le logiciel qui sera systématiquement exécuté pour afficher la simulation. Si il y a plusieurs écrans ce sera également lui qui sera lancé sur la machine distante, mais d'un point de vu suite logicielle il sera vu comme *bridgecommand secondaire*.

<img src="images/projets/mainbc.png" width="400">

### bridgecommand-mc

C'est le poste instructeur, il permet de visualiser le déplacement du bateau, ainsi que les autres embarcations sur une carte. Il permet de faire quelques ajustement en temps réel, comme par exemple déplacer le bateau ou modifier la météo.

<img src="images/projets/mc.png" width="400">

### bridgecommand-mh

C'est le binaire permettant la réunion des joueurs voulant participer à une session multijoueur. Il affiche également les constantes des joueurs.

<img src="images/projets/mh.png" width="400">

### bridgecommand-es

Il s'agit du serveur Enet permettant la communication entre tous les clients BC. Il n'est pas lancé automatiquement, mais peut-être lancé à chaque démarrage de BC via un script (voir [Lancer un script dans BC](ScripstBC))  
Pour plus d'info sur l'architecture réseau de la suite BC voir [Architecture réseau Bridge-Command](ArchNetBC)

### bridgecommand-ed

C'est le logiciel d'édition de scénario.

<img src="images/projets/editor.png" width="400">

### bridgecommand-ini

Permets de modifier les paramètres des logiciels suivants : bridgecommand-mc, bridgecommand, bridgecommand-mh et bridgecommand-rp

<img src="images/projets/settings.png" width="400">

### bridgecommand-rp

Permets d'afficher un répéteur de cap et de compas(obsolète avec le Conning OpenBridge)  

<img src="images/projets/rp.png" width="400">

### ShipEditor

Permets d'éditer les paramètres d'un navire. Ce logiciel a été développé pour le projet SOMOS et ne fait pas partie du projet initial. 

<img src="images/projets/shipeditor_v3.2.png" width="400">
