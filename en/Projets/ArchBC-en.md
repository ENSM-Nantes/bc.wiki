[Français](ArchBC) · **English** · [Español](ArchBC-es)

# SOMOS Bridge-Command architecture

This section describes the Bridge-Command (BC) ecosystem.  
As a reminder, BC comes from an open-source project developed and still maintained by James Packer. The user documentation is available on the official website: https://www.bridgecommand.co.uk/Documentation  
The following sections describe the BC-SOMOS architecture in more detail, along with the interactions between the binaries that make up the software suite.

## BC-SOMOS software suite

BC is a software suite made of the following binaries:

- bridgecommand-la
- bridgecommand-bc
- bridgecommand-mc
- bridgecommand-mh
- bridgecommand-es
- bridgecommand-ed
- bridgecommand-ini
- bridgecommand-rp
- ShipEditor

The following sections describe each binary and its role within the suite.

### bridgecommand-la

This is the launcher binary: the main menu from which all the other binaries are run, directly or indirectly.

<img src="images/projets/bc_launcher.png" width="200">
 
### bridgecommand-bc

This is the main simulation software. In this wiki it is often called the *main bridgecommand*, on the central screen. It is always run to display the simulation. If there are several screens, it is also the one started on the remote machine, but from the software suite's point of view it is then seen as a *secondary bridgecommand*.

<img src="images/projets/mainbc.png" width="400">

### bridgecommand-mc

This is the instructor station. It shows the movement of the ship and of the other vessels on a map, and allows a few real-time adjustments, such as moving the ship or changing the weather.

<img src="images/projets/mc.png" width="400">

### bridgecommand-mh

This binary gathers the players who want to join a multiplayer session. It also displays the players' data.

<img src="images/projets/mh.png" width="400">

### bridgecommand-es

This is the Enet server that handles communication between all BC clients. It is not started automatically, but it can be started each time BC starts by using a script (see [Running a script in BC](ScripstBC-en)).  
For more information on the network architecture of the BC suite, see [Bridge-Command network architecture](ArchNetBC-en)

### bridgecommand-ed

This is the scenario editor.

<img src="images/projets/editor.png" width="400">

### bridgecommand-ini

Edits the settings of the following programs: bridgecommand-mc, bridgecommand, bridgecommand-mh and bridgecommand-rp

<img src="images/projets/settings.png" width="400">

### bridgecommand-rp

Displays a heading and compass repeater (made obsolete by the OpenBridge Conning).

<img src="images/projets/rp.png" width="400">

### ShipEditor

Edits a ship's parameters. This program was developed for the SOMOS project and is not part of the original project.

<img src="images/projets/shipeditor_v3.2.png" width="400">
