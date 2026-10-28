[Français](ShipEditor) · **English** · [Español](ShipEditor-es)

# ShipEditor

This section specifies the [ShipEditor](https://github.com/ENSM-Nantes/ShipEditor) application.
  
This application edits the parameters/characteristics of the ships used in the BC-SOMOS simulator.

# Stack

- GTK4/GTKmm for the UI

## Principle

ShipEditor edits a JSON file through a simple graphical interface. This JSON file is then consumed by BC-SOMOS, which in turn uses the data it contains.

## Diagram

<img src="images/projets/boatjson.png" width="600">

## Screenshot

(as of July 2026)
<img src="images/projets/shipeditor_v3.2.png" width="600">

## Sections

ShipEditor has several sections, each defining different characteristics of a ship. They are explained below:

### General

- Boat name: The ship name to display
- Image name: The name of the thumbnail used
- Type of ship: The type of ship: Ferry, Container, RoRo, Tanker, BulkCarrier, Cargo, Tug or CruiseLiner.
- Type of ship (AIS): The type of ship according to the AIS standard ITU-R M.1371-6: https://www.itu.int/rec/R-REC-M.1371/en
- MMSI: The MMSI number, 9 characters max, digits only.  
- IMO: The IMO number, 9 characters max, digits only.
- Call Sign: The AIS call sign, 6 characters max, alphanumeric only.
- Destination: The ship's port of arrival.
- Description or additionnal infos: Any description or useful information to save for later use.

### 3D Mesh

The coordinate frame of a 3D mesh file is as follows:

<img src="images/projets/repere_mesh.png" width="400">

- File name: The name of the 3D file representing the ship. Accepted extensions: *.obj*, *.x* and *.3ds*. 
- Angle correction: The initial correction angle applied around the ship's Y axis. Unit: deg.
- Y correction: The height correction applied along the ship's Y axis. Unit: m.
- Scale factor: Scale factor of the 3D object, between 0 and 1. Unit: none. Defaults to 0, in which case the scale is computed from the ship's real size (Physical Characteristics below).
- Make Transparent: Some areas of the object may have been defined as transparent (e.g. glass/windows). Tick the box to enable transparency.
- View n°X: Defines a camera view on X, Y and Z. Default views can be set up and will later be available in BC-SOMOS. E.g. a bridge view, a stern view, a port/starboard view, etc. Ticking the "Top view" box gives an overhead, drone-style view.

### Physical Characteristics
- Rho(ρ): Water density (kg/m³). The density of surface seawater ranges from 1,020 to 1,029 kg/m³, depending on temperature and salinity. At depth in the oceans, high pressure can raise the density to around 1,050 kg/m³. Like most liquids, seawater is almost incompressible. The average surface density is 1.025 kg/L. It affects buoyancy and hydrodynamic forces. See https://en.wikipedia.org/wiki/Seawater

- Length (Lpp): The length between perpendiculars, written LPP, is a measurement used in naval architecture. It is the length between the forward perpendicular (FP) and the aft perpendicular (AP), which are lines normal to the waterline passing through the points where the immersed hull meets the waterplane. This measurement is commonly used as the reference length, notably for tonnage and stability calculations. Unit: m. See https://en.wikipedia.org/wiki/Length_between_perpendiculars

- Breadth (B): The overall breadth of the ship (B, Breadth) is the maximum width measured at midship (at the midship section, or main beam, which is the beam located at the ship's widest point). The term moulded breadth is used when the plating thickness is not included. Unit: m. See https://www.univ-usto.dz/images/coursenligne/Polycopie_construction_navires.pdf

- Draught (T): Draught is a fundamental concept in ship design, describing how deep a ship sits below the water surface. As shown in Figure 3.2, it is the vertical distance between the ship's waterline and the lowest part of the hull, the keel. When the ship is perfectly level, known in maritime terms as "even keel", the draught at the bow (front of the ship) is exactly the same as at the stern (rear of the ship). Unit: m. See https://www.univ-usto.dz/images/coursenligne/STNEI_AB.pdf

- Block Coefficient (Cb): The block coefficient is one of the coefficients used in naval architecture to design and compare ship hulls. It is the ratio of the immersed volume to the volume of the rectangular box that fully contains it. Large merchant ships, such as Capesize bulk carriers or supertankers, have very high block coefficients, reaching 0.90. At the other end, a sailing boat with fine lines may have a lower block coefficient, around 0.40. Unit: none. See https://en.wikipedia.org/wiki/Block_coefficient and https://www.univ-usto.dz/images/coursenligne/STNEI_AB.pdf

- Sub Water Volume (∇): The Sub Water Volume (∇), also called immersed volume, is the volume of the part of the ship below the waterline. Unit: m³.
          
- Longitudinal Center of Gravity (LCG): The longitudinal centre of gravity (LCG) is the longitudinal distance, forward or aft, from a chosen reference point, usually midship or the aft perpendicular. Unit: m. See https://www.linkedin.com/posts/marin-naqellari-0150b476_stability-maritime-seafarer-activity

- GM (Metacentric Height): The metacentric height (GM) is a measure of the initial static stability of a floating body. It is the distance between the ship's centre of gravity and its metacentre. A larger metacentric height means greater initial stability against capsizing. The metacentric height also affects the hull's natural roll period: very large metacentric heights go with shorter roll periods, which are uncomfortable for passengers. A metacentric height that is high enough, but not excessive, is therefore considered ideal for passenger ships. Unit: m. See https://en.wikipedia.org/wiki/Metacentric_height

- KM: The height of the metacentre above the keel is written KM. It is determined by calculations based on the ship's shape and dimensions, and is usually provided by the shipbuilder. GM=KM−KG. Unit: m. See https://www.univ-usto.dz/images/coursenligne/STNEI_AB.pdf

### Rudder

- Rudder Number: Number of rudders fitted on the ship. This information comes directly from the stern view or the General Arrangement drawing of the ship.
 
- Rudder Spacing: The distance between the two rudder axes on a ship fitted with two rudders. This information comes directly from the ship's drawings. Unit: m.

- Span Length: Vertical height of the rudder. The rudder span (BR) is the distance between the root and the tip of the rudder. The span is normally made as large as possible, which gives a high geometric aspect ratio and therefore optimal efficiency. However, the span is usually limited by the ship's characteristics (draught) and its operating profile (water depth). Experience shows that a common rudder span is around the propeller diameter. Unit: m. See https://www.tandfonline.com/doi/full/10.1080/17445302.2016.1178205

- Area Mobile Part (AR): The rudder area affects lift and drag. To generate the required manoeuvring forces and moments, the rudder (one or more) must have a large enough total area. Several rudders are used when the area of a single rudder is not enough to turn the ship at the required speed. One reason a rudder cannot have the required area is a shallow draught, as with inland vessels. However, a larger rudder area usually means higher resistance to forward motion. Unit: m². See https://www.tandfonline.com/doi/full/10.1080/17445302.2016.1178205

- Aspect Ratio: The rudder Aspect Ratio (AR) is a geometric parameter expressing the ratio between its height (span) and its width (chord). The rudder aspect ratio has the most significant influence on its hydrodynamic characteristics (Molland and Turnock). Two concepts are involved: geometric aspect ratio (ΛG) and effective aspect ratio (ΛE). ΛG is usually written ΛG= BR/CR. The effective aspect ratio (ΛE) is the actual aspect ratio used to compute hydrodynamic forces. In general, a rudder with a higher geometric aspect ratio can generate more lift and less drag (Whicker and Fehlner). ΛG= BR²/AR. However, a low geometric aspect ratio can improve manoeuvrability with a large stall angle (Molland and Turnock). As confirmed by rudder manufacturers, a common range of geometric aspect ratios for seagoing ships is 1.5 to 3, while the common range for inland vessels is 1 to 2. Unit: none. See https://www.tandfonline.com/doi/full/10.1080/17445302.2016.1178205

- Maximum Angle: The maximum rudder angle is the largest angle the rudder can reach relative to the ship's longitudinal axis. Typical values: ≈ 35° → standard value for most ships, and 45° to 70° → for special rudders: Becker rudder, Schilling rudder. Unit: deg. See https://www.wartsila.com/encyclopedia/term/rudder

- Maximum Speed: Maximum effective speed of the rudder. Unit: rad/s

## Propeller

- Propeller Number: Number of propellers fitted on the ship. This information comes directly from the stern view or the General Arrangement drawing of the ship.

- Propeller Diameter: The diameter of a propeller is the distance between the tips of two opposite blades (inscribed in a circle); the larger the diameter, the greater the drag induced by the blades (the frontal area increases). Unit: m. See http://seme.cer.free.fr/plaisance/helices-et-propulsion.php

- Backward Efficiency: Astern efficiency is a propeller's ability to produce thrust when the ship moves astern. Coefficient between 0 and 1. Unit: none.

- Rotation Direction: A propeller's rotation is always determined by looking at the installed propeller from aft towards the bow of the ship. Clockwise = right-handed. Anticlockwise = left-handed. See https://francehelices-marinepropulsion.blogspot.com/2017/10/les-helices-marines.html

- Propeller Spacing: The distance between the two propeller axes on a twin-rudder ship. This information comes directly from the ship's drawings. Unit: m.

## Engine

- Engine Number: The number of engines is the number of propulsion systems installed on board. This information is usually taken from the technical drawings or the propulsion system. Most merchant ships have a single main engine driving one propeller, while some ships, such as ferries or ships with high manoeuvrability requirements, may have two or more engines. The number of engines directly affects the ship's redundancy, safety and manoeuvring ability.

- Brand/Type: The manufacturer and model of the engine. This information identifies the engine's technical characteristics, such as efficiency, fuel consumption or dynamic behaviour. It is usually provided by the manufacturer and appears in the ship's technical documentation. This parameter matters for realistic modelling of the propulsion system in the simulator.

- Power: The engine power is the engine's ability to deliver mechanical energy to drive the propeller. It is directly linked to the ship's maximum speed and its ability to hold a given speed against resistance (wind, waves, current). More power gives higher speed or better performance under load, but also means higher fuel consumption. Unit: kW. See https://en.wikipedia.org/wiki/Marine_propulsion

- Maximum RPM: The maximum rotation speed at the engine output or the propeller shaft. This value sets the propeller's maximum rotation speed and directly affects the thrust generated. It is set by the mechanical limits of the engine and the propulsion system. Unit: rpm.

## Hull
The MMG hydrodynamic coefficients describe how the ship responds dynamically to motions and control inputs. They model the forces and moments acting on the hull along the three main motions: longitudinal (surge), lateral (sway) and rotation (yaw), plus roll. These coefficients are usually derived from tank tests or empirical models and are essential to simulate the ship's manoeuvrability correctly.
These coefficients cannot be edited; they come from the literature or are computed from the type of ship chosen in the *General* section.

- X - Surge (longitudinal motion)
- Y - Sway (lateral motion)
- N - Yaw (rotation)
- K - Roll (roll/heel)

## Sail
 
- Sail Number: The number of auxiliary propulsion devices installed on the ship. 
- Sail Type: The type of rig used. E.g. Rotor.
- Sail Size: The size of the rig(s), i.e. its main dimensions (height/diameter or height/width). E.g. for a rotor: 18x3. Unit: m.
- Sail n°X: The position of the rig(s) on the ship. X, Y and Z, Unit: m.

## GPS

- GPS: Tick the box if the ship has GPS reception.

## Depth sounder

- Depth sounder: Tick the box if the ship has a depth sounder.
- Max depth: The maximum depth the sounder can measure. Unit: m.

## RoT

- RoT: Tick the box if the ship can measure its rate of turn.

## Light
This section cannot be edited. It simply shows, in the ship's coordinate frame, the number of spotlights/lights the ship has and their positions, for night scenarios.

- Light number: Total number of lights on the ship.
- Light n°X: Position on the ship. X, Y and Z, Unit: m.
