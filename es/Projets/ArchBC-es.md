[Français](ArchBC) · [English](ArchBC-en) · **Español**

# Arquitectura de Bridge-Command SOMOS

Esta sección describe el ecosistema Bridge-Command (BC).  
Como recordatorio, BC procede de un proyecto de código abierto desarrollado y todavía mantenido por James Packer. La documentación de usuario está disponible en el sitio oficial: https://www.bridgecommand.co.uk/Documentation  
Las secciones siguientes describen con más detalle la arquitectura de BC-SOMOS y las interacciones entre los binarios que componen la suite de software.

## Suite de software BC-SOMOS

BC es una suite de software que contiene los siguientes binarios:

- bridgecommand-la
- bridgecommand-bc
- bridgecommand-mc
- bridgecommand-mh
- bridgecommand-es
- bridgecommand-ed
- bridgecommand-ini
- bridgecommand-rp
- ShipEditor

Las secciones siguientes describen uno por uno cada binario y su función dentro de la suite.

### bridgecommand-la

Es el binario de lanzamiento: el menú principal desde el que se ejecutan todos los demás binarios, directa o indirectamente.

<img src="images/projets/bc_launcher.png" width="200">
 
### bridgecommand-bc

Es el software de simulación principal. En esta wiki se le llama a menudo *bridgecommand principal*, en la pantalla central. Es el software que se ejecuta siempre para mostrar la simulación. Si hay varias pantallas, también es el que se lanza en la máquina remota, pero desde el punto de vista de la suite se le considera entonces un *bridgecommand secundario*.

<img src="images/projets/mainbc.png" width="400">

### bridgecommand-mc

Es el puesto del instructor. Permite ver en un mapa el desplazamiento del barco y de las demás embarcaciones, y hacer algunos ajustes en tiempo real, como mover el barco o cambiar la meteorología.

<img src="images/projets/mc.png" width="400">

### bridgecommand-mh

Es el binario que reúne a los jugadores que quieren participar en una sesión multijugador. También muestra los datos de los jugadores.

<img src="images/projets/mh.png" width="400">

### bridgecommand-es

Es el servidor Enet que permite la comunicación entre todos los clientes BC. No se inicia automáticamente, pero puede lanzarse en cada inicio de BC mediante un script (ver [Ejecutar un script en BC](ScripstBC-es)).  
Para más información sobre la arquitectura de red de la suite BC, ver [Arquitectura de red de Bridge-Command](ArchNetBC-es)

### bridgecommand-ed

Es el editor de escenarios.

<img src="images/projets/editor.png" width="400">

### bridgecommand-ini

Permite modificar los parámetros de los siguientes programas: bridgecommand-mc, bridgecommand, bridgecommand-mh y bridgecommand-rp

<img src="images/projets/settings.png" width="400">

### bridgecommand-rp

Muestra un repetidor de rumbo y de compás (obsoleto con el Conning OpenBridge).

<img src="images/projets/rp.png" width="400">

### ShipEditor

Permite editar los parámetros de un buque. Este programa se desarrolló para el proyecto SOMOS y no forma parte del proyecto original.

<img src="images/projets/shipeditor_v3.2.png" width="400">
