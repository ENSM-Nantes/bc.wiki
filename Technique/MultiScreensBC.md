**Français** · [English](MultiScreensBC-en) · [Español](MultiScreensBC-es)

# Configurer les écrans secondaires dans Bridge-Command

Pour utiliser une configuration en multi écrans sur BC, il faut au préalable s'assurer que le serveur Enet sera bien exécuté à chaque lancement de simulation, voir [Lancer un script dans BC](ScripstBC).

Il faut ensuite configurer l'adresse du serveur Enet sur les exécutables, comme suivant : 

<img src="images/technique/server_conf.png" width="600">

Lancer ensuite le second BC, en cochant la case "Use as Secondary display", comme suivant :

<img src="images/technique/secondary_display.png" width="600">

Lancer maintenant le premier BC, en choisissant le scénario souhaité, le second BC va se lancer automatiquement avec le bon scénario.
