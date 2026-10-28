[Français](ArchNetBC) · [English](ArchNetBC-en) · **Español**

# Arquitectura de red del simulador

Esta sección describe la arquitectura de red que rige el simulador SOMOS.

# Protocolo/Librería

La librería utilizada en BridgeCommand (BC) es Enet (http://enet.bespin.org/) sobre UDP.

# Flujos

Cada entidad de software del simulador es un cliente que se comunica con un único servidor: *bridgecommand-es*. Cada mensaje tiene su propia cabecera, ver la tabla siguiente:

| Emisor | Cabecera | Descripción | Consumidor |
|---|---|---|---|
| Map Controller (*bridgecommand-mc*) | "MC" | Mensaje que modifica ciertos parámetros de la simulación (posición del barco, meteorología,...) | Bridge-Command principal (*bridgecommand-bc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "BC" | Mensaje con la información principal del barco (posición, velocidad, rumbo,...) | Bridge-Command secundario (*bridgecommand-bc*) y Map Controller (*bridgecommand-mc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "SD" | Mensaje que pone fin a la simulación | Bridge-Command secundario (*bridgecommand-bc*) y Map Controller (*bridgecommand-mc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "SCN" | Mensaje que define el escenario inicial que se cargará (mapa, otros barcos, coordenadas GPS,...) | Bridge-Command secundario (*bridgecommand-bc*), Bridge-Command principal solo en modo Multijugador (*bridgecommand-bc*) y Map Controller (*bridgecommand-mc*) |
| Bridge-Command principal solo en modo Multijugador (*bridgecommand-bc*) | "MPF" | Mensaje con la información mínima del barco (posición, velocidad, rumbo y RoT) | Bridge-Command Multijugador Hub (*bridgecommand-mh*) |
| Bridge-Command Multijugador Hub (*bridgecommand-mh*) | "MH" | Mensaje con la información mínima del barco (posición, velocidad, rumbo y RoT) | Bridge-Command principal solo en modo Multijugador (*bridgecommand-bc*) |
| Bridge-Command principal (*bridgecommand-bc*) | "OS" | Mensaje con información mínima del barco (posición, velocidad, rumbo y meteorología) | *WindInject* (utilidad que inyecta una malla de viento) o *PolarManagement* (lee la potencia generada por un sistema vélico) |
| *WindInject* (utilidad que inyecta una malla de viento) | "WI" | Mensaje que contiene únicamente un valor de viento verdadero | Bridge-Command secundario (*bridgecommand-bc*) y Map Controller (*bridgecommand-mc*) |

# Diagrama

Las comunicaciones pueden representarse esquemáticamente como en el siguiente ejemplo:

<img src="images/projets/enet_schema_1_.png" width="600">

# Interfaz

Esta sección detalla cada campo de los mensajes indicados en la tabla de la sección [#Flujos](#flujos).

## Mensaje MC

Todo el mensaje está en formato ASCII, los campos se separan con una coma "," y el carácter de fin de mensaje es una almohadilla "#"

### Modificar el "leg" de un barco

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "CL" | Change Leg |
| "MC" | ship | número del barco |
| "MC" | leg | número del leg |
| "MC" | legCourse | rumbo del barco |
| "MC" | legSpeed | velocidad del barco |
| "MC" | legDistance | distancia del leg |

*Ejemplo: MCCL,1,2,90,12,10#*

### Eliminar el "leg" de un barco

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "DL" | Delete Leg |
| "MC" | ship | número del barco |
| "MC" | leg | número del leg |

*Ejemplo: MCDL,1,2#*

### Añadir un "leg" a un barco

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "AL" | Add Leg |
| "MC" | ship | número del barco |
| "MC" | leg | número del leg |
| "MC" | legCourse | rumbo del barco |
| "MC" | legSpeed | velocidad del barco |
| "MC" | legDistance | distancia del leg |

*Ejemplo: MCAL,1,2,90,12,10#*

### Cambiar la posición de un barco

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "RS" | Replace Ship |
| "MC" | ship | número del barco |
| "MC" | posX | posición X del barco |
| "MC" | posY | posición Y del barco |

*Ejemplo: MCRS,1,100,200#*

### Modificar el MMSI de un barco

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "MM" | Modify Mmsi |
| "MC" | ship | número del barco |
| "MC" | mmsi | Número MMSI |

*Ejemplo: MCMM,1,123456789#*

### Señalar un hombre al agua

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "MO" | Man Overboard |
| "MC" | mob | 1: hombre al agua <br>-1: hombre recuperado |

*Ejemplo: MCMO,-1#*

### Provocar un fallo/Reparar la bomba del timón

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "RW" | Rudder Working |
| "MC" | rudder | número de la bomba (1 o 2) |
| "MC" | state | estado de la bomba (0: avería/1: operativa) |

*Ejemplo: MCRW,2,0#*

### Provocar un fallo/Reparar el retorno de posición del timón

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "RF" | Rudder Followup |
| "MC" | state | estado del followup (0: avería/1: operativo) |

*Ejemplo: MCRF,0#*

### Modificar la meteorología

| Cabecera | Campo | Descripción |
|---|---|---|
| "MC" | "SW" | Set Weather |
| "MC" | weather | Nivel de oleaje (entre 0 y 1) |
| "MC" | rain | Intensidad de la lluvia (entre 0 y 1) |
| "MC" | visibility | Visibilidad (entre 0 y 1) |
| "MC" | windDirection | Dirección del viento verdadero (entre 0 y 360°) |
| "MC" | windSpeed | Velocidad del viento verdadero (entre 0 y 50 knts) |
| "MC" | streamDirection | Dirección del oleaje |
| "MC" | streamSpeed | Velocidad del oleaje |
| "MC" | streamOverride | ??? (0 o 1) |

 

*Ejemplo: MCSW,0,0,1,90,25,20,2,0#*

## Mensaje BC

Todo el mensaje está en formato ASCII, los campos se separan con una coma "," (salvo los legs, que usan ":") y cada bloque del mensaje con una almohadilla "#"

### Información de la simulación en curso

| Cabecera | Campo | Descripción | Bloque |
|---|---|---|---|
| "BC" | timeStamp | Fecha actual (en segundos POSIX) | Bloque "TimeStamp" |
| "BC" | timeOffset | Fecha del día del escenario (en segundos POSIX) | Bloque "TimeStamp" |
| "BC" | timeDelta | Tiempo transcurrido desde el inicio del día del escenario (en segundos) | Bloque "TimeStamp" |
| "BC" | accel | Coeficiente de aceleración del tiempo | Bloque "TimeStamp" |
| "BC" | "#" | Fin del bloque "Time" | Bloque "TimeStamp" |
| "BC" | posX | posición X del barco | Bloque "ShipInfos" |
| "BC" | posY | posición Y del barco | Bloque "ShipInfos" |
| "BC" | heading | Rumbo del barco | Bloque "ShipInfos" |
| "BC" | rot | Rate of Turn | Bloque "ShipInfos" |
| "BC" | pitch | Cabeceo del barco | Bloque "ShipInfos" |
| "BC" | roll | Balance del barco | Bloque "ShipInfos" |
| "BC" | sog | Velocidad sobre el fondo | Bloque "ShipInfos" |
| "BC" | cog | Rumbo sobre el fondo | Bloque "ShipInfos" |
| "BC" | rudder | Ángulo del timón | Bloque "ShipInfos" |
| "BC" | wheel | Consigna del timón | Bloque "ShipInfos" |
| "BC" | portRPM | Velocidad de rotación del motor de babor | Bloque "ShipInfos" |
| "BC" | stbdRPM | Velocidad de rotación del motor de estribor | Bloque "ShipInfos" |
| "BC" | "#" | Fin del bloque "ShipInfos" | Bloque "ShipInfos" |
| "BC" | otherships | Número de otros barcos | Bloque "Number" |
| "BC" | otherbuoys | Número de boyas | Bloque "Number" |
| "BC" | mobVisible | ¿Mostrar el mob? (0 o 1) | Bloque "Number" |
| "BC" | nLines | Número de líneas | Bloque "Number" |
| "BC" | "#" | Fin del bloque "Number" | Bloque "Number" |
| "BC" | posX | posición X del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | posY | posición Y del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | heading | Rumbo del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | speed | Velocidad del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | "0" | Vacío | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | "0" | Vacío | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | mmsi | Número MMSI | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | legs | Número de legs del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "BC" | legCourse | rumbo del barco | Bloque "legs"<br>Repetido una vez por leg |
| "BC" | legSpeed | velocidad del barco | Bloque "legs"<br>Repetido una vez por leg |
| "BC" | legDistance | distancia del leg | Bloque "legs"<br>Repetido una vez por leg |
| "BC" | "/" | Separador de fin de leg | Bloque "legs"<br>Repetido una vez por leg |
| "BC" | "!" | Separador de fin de other ships | Bloque "legs"<br>Repetido una vez por leg |
| "BC" | "#" | Fin del bloque "Other Ships" |  |
| "BC" | posX | posición X de la boya | Bloque "Buoys"<br>Repetido una vez por boya |
| "BC" | posY | posición Y de la boya | Bloque "Buoys"<br>Repetido una vez por boya |
| "BC" | "!" | Separador de fin de boya | Bloque "Buoys"<br>Repetido una vez por boya |
| "BC" | "#" | Fin del bloque "Buoys" |  |
| "BC" | mobX | posición X del mob | Bloque "MOB" |
| "BC" | mobY | posición Y del mob | Bloque "MOB" |
| "BC" | "#" | Fin del bloque "MOB" | Bloque "MOB" |
| "BC" | loop | Contador de bucle del hilo principal | Bloque "Loop" |
| "BC" | "#" | Fin del bloque "Loop" | Bloque "Loop" |
| "BC" | weather | Nivel de oleaje (entre 0 y 1) | Bloque "Weather" |
| "BC" | visibility | Visibilidad (entre 0 y 1) | Bloque "Weather" |
| "BC" | windDirection | Dirección del viento verdadero (entre 0 y 360°) | Bloque "Weather" |
| "BC" | rain | Intensidad de la lluvia (entre 0 y 1) | Bloque "Weather" |
| "BC" | windSpeed | Velocidad del viento verdadero (entre 0 y 50 knts) | Bloque "Weather" |
| "BC" | streamDirection | Dirección del oleaje | Bloque "Weather" |
| "BC" | streamSpeed | Velocidad del oleaje | Bloque "Weather" |
| "BC" | streamOverride | ??? (0 o 1) | Bloque "Weather" |
| "BC" | "#" | Fin del bloque "Weather" | Bloque "Weather" |
| "BC" | "0" | Vacío | Bloque vacío |
| "BC" | "0" | Vacío | Bloque vacío |
| "BC" | "0" | Vacío | Bloque vacío |
| "BC" | "#" | Fin del bloque vacío | Bloque vacío |
| "BC" | view | Número de la vista de cámara | Bloque "Camera View" |
| "BC" | "#" | Fin del bloque "Camera View" | Bloque "Camera View" |
| "BC" | "0" | Vacío | Bloque vacío |
| "BC" | "#" | Fin del bloque vacío | Bloque vacío |
| "BC" | lineStartX | Posición X del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineStartY | Posición Y del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineStartZ | Posición Z del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineEndX | Posición X del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineEndY | Posición Y del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineEndZ | Posición Z del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineStartType | Tipo de la línea (inicio) | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineEndType | Tipo de la línea (final) | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineStartID | ID de la línea (inicio) | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineEndID | ID de la línea (final) | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineLength | Longitud de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineStrain | Tensión de rotura de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | lineTension | Tensión de rotura de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | shipMass | Masa del barco | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | keepSlack | ??? (0 o 1) | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | heaveIn | ??? (0 o 1) | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | "!" | Separador de fin de línea | Bloque "Lines"<br>Repetido una vez por línea |
| "BC" | "#" | Fin del bloque "Lines" |  |
| "BC" | wheel | Consigna del timón | Bloque "Controls" |
| "BC" | rudder | Posición del timón | Bloque "Controls" |
| "BC" | portEngine | potencia del motor de babor | Bloque "Controls" |
| "BC" | stbdEngine | potencia del motor de estribor | Bloque "Controls" |
| "BC" | portAngSchottel | ángulo del schottel de babor | Bloque "Controls" |
| "BC" | stbdAngSchottel | ángulo del schottel de estribor | Bloque "Controls" |
| "BC" | portThrustSchottel | potencia del schottel de babor | Bloque "Controls" |
| "BC" | stbdThrustSchottel | potencia del schottel de estribor | Bloque "Controls" |
| "BC" | bowThrust | potencia de la hélice de proa | Bloque "Controls" |
| "BC" | sternThrust | potencia de la hélice de popa | Bloque "Controls" |

## Mensaje SD

Todo el mensaje está en formato ASCII

### Cerrar los bridgecommand-bc secundarios

| Cabecera | Campo | Descripción |
|---|---|---|
| "SD" | "" | Envío de la señal ShutDown |

*Ejemplo: SD*

## Mensaje SCN

Todo el mensaje está en formato ASCII, los campos se separan con una almohadilla "#"

### Enviar la información del escenario

| Cabecera | Campo | Descripción |
|---|---|---|
| "SCN" | "3" | Escenario en formato 3 |
| "SCN" | scenarioName | Nombre del escenario que se va a jugar |
| "SCN" | worldName | Nombre del mapa |
| "SCN" | startTime | Hora de inicio del escenario |
| "SCN" | startDay | Día de inicio del escenario |
| "SCN" | startMonth | Mes de inicio del escenario |
| "SCN" | startYear | Año de inicio del escenario |
| "SCN" | sunRise | Salida del sol |
| "SCN" | sunSet | Puesta del sol |
| "SCN" | weather | Nivel de oleaje (entre 0 y 1) |
| "SCN" | rain | Intensidad de la lluvia (entre 0 y 1) |
| "SCN" | visibility | Visibilidad (entre 0 y 1) |
| "SCN" | windDirection | Dirección del viento verdadero (entre 0 y 360°) |
| "SCN" | windSpeed | Velocidad del viento verdadero (entre 0 y 50 knts) |
| "SCN" | "0" | Vacío |
| "SCN" | "0" | Vacío (repetido una vez por barco del escenario) |

## Mensaje MPF

Todo el mensaje está en formato ASCII, los campos se separan con una almohadilla "#" salvo en el bloque "Lines", que usa ","

### Enviar un feedback multijugador

| Cabecera | Campo | Descripción | Bloque |
|---|---|---|---|
| "MPF" | posX | posición X del barco | Bloque "ShipInfos" |
| "MPF" | posY | posición Y del barco | Bloque "ShipInfos" |
| "MPF" | heading | Rumbo del barco | Bloque "ShipInfos" |
| "MPF" | rot | Rate of Turn | Bloque "ShipInfos" |
| "MPF" | sog | Velocidad sobre el fondo | Bloque "ShipInfos" |
| "MPF" | timeDelta | Tiempo transcurrido desde el inicio del día del escenario (en segundos) | Bloque "ShipInfos" |
| "MPF" | lineStartX | Posición X del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineStartY | Posición Y del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineStartZ | Posición Z del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineEndX | Posición X del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineEndY | Posición Y del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineEndZ | Posición Z del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineStartType | Tipo de la línea (inicio) | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineEndType | Tipo de la línea (final) | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineStartID | ID de la línea (inicio) | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineEndID | ID de la línea (final) | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineLength | Longitud de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineStrain | Tensión de rotura de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | lineTension | Tensión de rotura de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | shipMass | Masa del barco | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | keepSlack | ??? (0 o 1) | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | heaveIn | ??? (0 o 1) | Bloque "Lines"<br>Repetido una vez por línea |
| "MPF" | "!" | Separador de fin de línea | Bloque "Lines"<br>Repetido una vez por línea |

## Mensaje MH

Todo el mensaje está en formato ASCII, los campos se separan con una coma "," y cada bloque del mensaje con una almohadilla "#"

### Enviar información mínima al hub multijugador

| Cabecera | Campo | Descripción | Bloque |
|---|---|---|---|
| "MH" | timeStamp | Fecha actual (en segundos POSIX) | Bloque "TimeStamp" |
| "MH" | timeOffset | Fecha del día del escenario (en segundos POSIX) | Bloque "TimeStamp" |
| "MH" | timeDelta | Tiempo transcurrido desde el inicio del día del escenario (en segundos) | Bloque "TimeStamp" |
| "MH" | accel | Coeficiente de aceleración del tiempo | Bloque "TimeStamp" |
| "MH" | "#" | Fin del bloque "Time" | Bloque "TimeStamp" |
| "MH" | "0" | vacío | Bloque vacío |
| "MH" | "#" | Fin del bloque vacío | Bloque vacío |
| "MH" | otherships | Número de otros barcos | Bloque "Number" |
| "MH" | "0" | vacío | Bloque "Number" |
| "MH" | "0" | vacío | Bloque "Number" |
| "MH" | nLines | Número de líneas | Bloque "Number" |
| "MH" | "#" | Fin del bloque "Number" | Bloque "Number" |
| "MH" | posX | posición X del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | posY | posición Y del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | heading | Rumbo del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | speed | Velocidad del barco | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | rot | Rate of Turn | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | "0" | vacío | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | "0" | vacío | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | "0" | vacío | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | "0!" | vacío | Bloque "Other Ships"<br>Repetido una vez por barco |
| "MH" | "#" | Fin del bloque "Other Ships" |  |
| "MH" | "4" | vacío | Bloque 4 vacío |
| "MH" | "#" | Fin del bloque 4 vacío | Bloque 4 vacío |
| "MH" | "5" | vacío | Bloque 5 vacío |
| "MH" | "#" | Fin del bloque 5 vacío | Bloque 5 vacío |
| "MH" | "6" | vacío | Bloque 6 vacío |
| "MH" | "#" | Fin del bloque 6 vacío | Bloque 6 vacío |
| "MH" | "7" | vacío | Bloque 7 vacío |
| "MH" | "#" | Fin del bloque 7 vacío | Bloque 7 vacío |
| "MH" | "8" | vacío | Bloque 8 vacío |
| "MH" | "#" | Fin del bloque 8 vacío | Bloque 8 vacío |
| "MH" | "9" | vacío | Bloque 9 vacío |
| "MH" | "#" | Fin del bloque 9 vacío | Bloque 9 vacío |
| "MH" | "10" | vacío | Bloque 10 vacío |
| "MH" | "#" | Fin del bloque 10 vacío | Bloque 10 vacío |
| "MH" | lineStartX | Posición X del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineStartY | Posición Y del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineStartZ | Posición Z del inicio de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineEndX | Posición X del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineEndY | Posición Y del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineEndZ | Posición Z del final de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineStartType | Tipo de la línea (inicio) | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineEndType | Tipo de la línea (final) | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineStartID | ID de la línea (inicio) | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineEndID | ID de la línea (final) | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineLength | Longitud de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineStrain | Tensión de rotura de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | lineTension | Tensión de rotura de la línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | shipMass | Masa del barco | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | keepSlack | ??? (0 o 1) | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | heaveIn | ??? (0 o 1) | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | "!" | Separador de fin de línea | Bloque "Lines"<br>Repetido una vez por línea |
| "MH" | "#" | Fin del bloque "Lines" |  |
| "MH" | "12" | vacío | Bloque 12 vacío |

## Mensaje OS

Todo el mensaje está en formato ASCII, los campos se separan con una coma ","

### Enviar información mínima a herramientas de terceros (p. ej.: PolarManagement)

| Cabecera | Campo | Descripción |
|---|---|---|
| "OS" | lat | latitud del barco |
| "OS" | long | longitud del barco |
| "OS" | heading | Rumbo del barco |
| "OS" | rot | Rate of Turn |
| "OS" | stw | Velocidad del barco en el agua |
| "OS" | twa | Dirección del viento verdadero (entre 0 y 360°) |
| "OS" | tws | Velocidad del viento verdadero (entre 0 y 50 knts) |
| "OS" | awa | Dirección del viento aparente |
| "OS" | aws | Velocidad del viento aparente |

## Mensaje WI

Todo el mensaje está en formato ASCII, los campos se separan con una coma ","

### Enviar la información de viento verdadero

| Cabecera | Campo | Descripción |
|---|---|---|
| "WI" | twa | Dirección del viento verdadero (entre 0 y 360°) |
| "WI" | tws | Velocidad del viento verdadero (entre 0 y 50 knts) |
