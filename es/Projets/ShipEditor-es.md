[Français](ShipEditor) · [English](ShipEditor-en) · **Español**

# ShipEditor

Esta sección especifica la aplicación [ShipEditor](https://github.com/ENSM-Nantes/ShipEditor).
  
Esta aplicación permite editar los parámetros/características de los buques utilizados en el simulador BC-SOMOS.

# Stack

- GTK4/GTKmm para la interfaz

## Principio

ShipEditor permite editar un archivo JSON mediante una interfaz gráfica sencilla. Este archivo JSON lo consume después BC-SOMOS, que a su vez explota los datos que contiene.

## Esquema

<img src="images/projets/boatjson.png" width="600">

## Captura de pantalla

(aspecto en julio de 2026)
<img src="images/projets/shipeditor_v3.2.png" width="600">

## Secciones

ShipEditor tiene varias secciones que definen distintas características de un buque. Se explican a continuación:

### General

- Boat name: El nombre del buque que se mostrará
- Image name: El nombre de la miniatura utilizada
- Type of ship: El tipo de buque: Ferry, Container, RoRo, Tanker, BulkCarrier, Cargo, Tug o CruiseLiner.
- Type of ship (AIS): El tipo de buque según la norma AIS ITU-R M.1371-6: https://www.itu.int/rec/R-REC-M.1371/es
- MMSI: El número MMSI, 9 caracteres máx., solo numérico.  
- IMO: El número IMO, 9 caracteres máx., solo numérico.
- Call Sign: El distintivo de llamada AIS, 6 caracteres máx., solo alfanumérico.
- Destination: El puerto de llegada del buque.
- Description or additionnal infos: Cualquier descripción o información útil que se quiera guardar para un uso posterior.

### 3D Mesh

El sistema de referencia de un archivo mesh 3D es el siguiente:

<img src="images/projets/repere_mesh.png" width="400">

- File name: El nombre del archivo 3D que representa el buque. Extensiones aceptadas: *.obj*, *.x* y *.3ds*. 
- Angle correction: El ángulo de corrección inicial que se aplica alrededor del eje Y del buque. Unidad: grados.
- Y correction: La corrección de altura que se aplica en el eje Y del buque. Unidad: m.
- Scale factor: Coeficiente de escala del objeto 3D, entre 0 y 1. Unidad: adimensional. Por defecto vale 0, y la escala se calcula a partir del tamaño real del buque (Physical Characteristics, más abajo).
- Make Transparent: Algunas zonas del objeto pueden haberse definido como transparentes (p. ej.: cristales/ventanas). Marque la casilla para activar la transparencia.
- View n°X: Definición de una vista de cámara en X, Y y Z. Se pueden configurar vistas por defecto, que estarán disponibles más tarde en BC-SOMOS. P. ej.: una vista del puente, una vista de popa, una vista de babor/estribor, etc. Marcar la casilla "Top view" da una vista cenital, tipo dron.

### Physical Characteristics
- Rho(ρ): Densidad del agua (kg/m³). La densidad del agua de mar en superficie varía de 1 020 a 1 029 kg/m³, según la temperatura y la salinidad. En profundidad, en los océanos, la alta presión puede aumentar la densidad hasta valores del orden de 1 050 kg/m³. El agua de mar, como la mayoría de los líquidos, es prácticamente incompresible. La densidad media en superficie es de 1,025 kg/L. Influye en la flotabilidad y en las fuerzas hidrodinámicas. Ver https://en.wikipedia.org/wiki/Seawater

- Length (Lpp): La eslora entre perpendiculares, indicada LPP, es una medida usada en arquitectura naval. Corresponde a la longitud entre la perpendicular de proa (PPR) y la perpendicular de popa (PPP), que son rectas normales a la flotación que pasan por los puntos de intersección de la carena sumergida con el plano de flotación. Esta medida se usa habitualmente como longitud de referencia, en particular para los cálculos de arqueo y de estabilidad del buque. Unidad: m. Ver https://es.wikipedia.org/wiki/Eslora_entre_perpendiculares

- Breadth (B): La manga máxima del buque (B, Breadth) es la anchura máxima medida en la sección media del buque (en la cuaderna maestra, o bao maestro, que es el bao situado en la parte más ancha del buque). Se habla también de manga de trazado cuando no se incluye el espesor del forro. Unidad: m. Ver https://www.univ-usto.dz/images/coursenligne/Polycopie_construction_navires.pdf

- Draught (T): El calado, en inglés Draught, es un concepto fundamental en el diseño naval, que describe la profundidad a la que un buque está sumergido bajo la superficie del agua. Esta medida, como se muestra en la Figura 3.2, es la distancia vertical entre la línea de flotación del buque y la parte más baja del casco, la quilla. Cuando el buque está en equilibrio perfecto, lo que en términos marítimos se llama "en aguas iguales" o "even keel" en inglés, el calado en la proa (parte delantera del buque) coincide exactamente con el de la popa (parte trasera del buque). Unidad: m. Ver https://www.univ-usto.dz/images/coursenligne/STNEI_AB.pdf

- Block Coefficient (Cb): El coeficiente de bloque es uno de los coeficientes usados en arquitectura naval para diseñar y comparar el casco de un buque. Es igual a la relación entre el volumen de la parte sumergida y el volumen del paralelepípedo rectángulo que la contiene por completo. Los grandes buques mercantes, como los graneleros Capesize o los superpetroleros, tienen coeficientes de bloque muy altos, de hasta 0,90. En el extremo opuesto, un velero de líneas finas puede tener un coeficiente de bloque más bajo, del orden de 0,40. Unidad: adimensional. Ver https://es.wikipedia.org/wiki/Coeficiente_de_bloque y https://www.univ-usto.dz/images/coursenligne/STNEI_AB.pdf

- Sub Water Volume (∇): El Sub Water Volume (∇), llamado también volumen sumergido, representa el volumen de la parte del buque situada bajo la línea de flotación. Unidad: m³.
          
- Longitudinal Center of Gravity (LCG): El centro de gravedad longitudinal (LCG) es la distancia longitudinal, hacia proa o hacia popa, respecto a un punto de referencia elegido, generalmente la sección media del buque o la perpendicular de popa. Unidad: m. Ver https://www.linkedin.com/posts/marin-naqellari-0150b476_stability-maritime-seafarer-activity

- GM (Metacentric Height): La altura metacéntrica (GM) es una medida de la estabilidad estática inicial de un cuerpo flotante. Se calcula como la distancia entre el centro de gravedad del buque y su metacentro. Una altura metacéntrica mayor implica una mayor estabilidad inicial frente al vuelco. La altura metacéntrica también influye en el periodo natural de balance del casco: alturas metacéntricas muy grandes se asocian a periodos de balance más cortos, incómodos para los pasajeros. Por ello, una altura metacéntrica suficientemente alta, pero no excesiva, se considera ideal para los buques de pasaje. Unidad: m. Ver https://en.wikipedia.org/wiki/Metacentric_height

- KM: La altura del metacentro sobre la quilla se indica KM. Esta altura se determina mediante cálculos basados en la forma y las dimensiones del buque y normalmente la proporciona el constructor. GM=KM−KG. Unidad: m. Ver https://www.univ-usto.dz/images/coursenligne/STNEI_AB.pdf

### Rudder

- Rudder Number: Número de timones instalados en el buque. Esta información se obtiene directamente del plano de formas de popa (stern view) o del plano de disposición general (General Arrangement) del buque.
 
- Rudder Spacing: Es la distancia entre los dos ejes de los timones en un buque con dos timones. Esta información se obtiene directamente del plano del buque. Unidad: m.

- Span Length: Altura vertical del timón. La envergadura del timón (BR) es la distancia entre la raíz y el extremo de la pala. Normalmente se busca que esta envergadura sea lo mayor posible, lo que da un alargamiento geométrico elevado, garantía de una eficacia y un rendimiento óptimos. Sin embargo, la envergadura suele estar limitada por las características del buque (calado) y por los perfiles operativos (profundidad del agua). La experiencia muestra que un valor habitual de la envergadura del timón es del orden del diámetro de la hélice. Unidad: m. Ver https://www.tandfonline.com/doi/full/10.1080/17445302.2016.1178205

- Area Mobile Part (AR): La superficie del timón influye en la sustentación y en la resistencia. Para generar las fuerzas y momentos de maniobra necesarios, el timón (uno o varios) debe tener una superficie total suficiente. Se usan varios timones cuando la superficie de uno solo no basta para hacer virar el buque a la velocidad requerida. Una de las razones por las que el timón no puede tener la superficie necesaria es el poco calado del buque, como en los buques de navegación interior. Sin embargo, una superficie de timón mayor suele implicar una mayor resistencia al avance. Unidad: m². Ver https://www.tandfonline.com/doi/full/10.1080/17445302.2016.1178205

- Aspect Ratio: El Aspect Ratio (AR) del timón es un parámetro geométrico que expresa la relación entre su altura (span) y su anchura (cuerda). La relación de aspecto del timón es lo que más influye en sus características hidrodinámicas (Molland y Turnock). Intervienen dos conceptos: el alargamiento geométrico (ΛG) y el alargamiento efectivo (ΛE). ΛG se expresa generalmente como ΛG= BR/CR. El alargamiento efectivo (ΛE) es el alargamiento real utilizado para calcular las fuerzas hidrodinámicas. En general, un timón con mayor alargamiento geométrico puede generar más sustentación y menos resistencia (Whicker y Fehlner). ΛG= BR²/AR. Sin embargo, una relación de aspecto geométrica baja puede mejorar la maniobrabilidad con un ángulo de entrada en pérdida grande (Molland y Turnock). Según confirman los fabricantes de timones, un rango habitual de relaciones de aspecto geométricas para los buques de altura es de 1,5 a 3, mientras que para los buques de navegación interior es de 1 a 2. Unidad: adimensional. Ver https://www.tandfonline.com/doi/full/10.1080/17445302.2016.1178205

- Maximum Angle: El ángulo máximo del timón es el mayor ángulo que puede alcanzar el timón respecto al eje longitudinal del buque. Valores típicos: ≈ 35° → valor estándar para la mayoría de los buques, y de 45° a 70° → para timones especiales: timón Becker, timón Schilling. Unidad: grados. Ver https://www.wartsila.com/encyclopedia/term/rudder

- Maximum Speed: Velocidad máxima de eficacia del timón. Unidad: rad/s

## Propeller

- Propeller Number: Número de hélices instaladas en el buque. Esta información se obtiene directamente del plano de formas de popa (stern view) o del plano de disposición general (General Arrangement) del buque.

- Propeller Diameter: El diámetro de una hélice es la distancia entre los extremos de dos palas opuestas (inscritas en un círculo); cuanto mayor es el diámetro, mayor es la resistencia inducida por las palas (aumenta la sección maestra). Unidad: m. Ver http://seme.cer.free.fr/plaisance/helices-et-propulsion.php

- Backward Efficiency: El rendimiento en marcha atrás representa la capacidad de una hélice para producir empuje cuando el buque se desplaza marcha atrás. Coeficiente entre 0 y 1. Unidad: adimensional.

- Rotation Direction: El sentido de giro de una hélice se determina siempre mirando la hélice instalada desde popa hacia proa. Sentido horario = dextrógira. Sentido antihorario = levógira. Ver https://francehelices-marinepropulsion.blogspot.com/2017/10/les-helices-marines.html

- Propeller Spacing: Es la distancia entre los dos ejes de las hélices en un buque con dos timones. Esta información se obtiene directamente del plano del buque. Unidad: m.

## Engine

- Engine Number: El número de motores corresponde al número de sistemas de propulsión instalados a bordo. Esta información suele determinarse a partir de los planos técnicos o del sistema de propulsión. La mayoría de los buques mercantes tienen un único motor principal que acciona una hélice, mientras que algunos buques, como los ferris o los buques con altas exigencias de maniobrabilidad, pueden tener dos o más motores. El número de motores influye directamente en la redundancia, la seguridad y la capacidad de maniobra del buque.

- Brand/Type: El fabricante y el modelo del motor utilizado. Estos datos permiten identificar las características técnicas del motor, como su rendimiento, su consumo o su comportamiento dinámico. Normalmente los proporciona el fabricante y figuran en la documentación técnica del buque. Este parámetro es importante para obtener un modelado realista del sistema de propulsión en el simulador.

- Power: La potencia del motor representa su capacidad para suministrar energía mecánica para accionar la hélice. Está directamente relacionada con la velocidad máxima del buque y con su capacidad para mantener una velocidad determinada frente a resistencias (viento, olas, corriente). Una mayor potencia permite alcanzar más velocidad o un mejor rendimiento con carga, pero también implica un mayor consumo de combustible. Unidad: kW. Ver https://es.wikipedia.org/wiki/Propulsión_marina

- Maximum RPM: La velocidad de rotación máxima a la salida del motor o del eje de la hélice. Este valor determina la velocidad máxima de rotación de la hélice e influye directamente en el empuje generado. Lo fijan los límites mecánicos del motor y del sistema de propulsión. Unidad: rpm.

## Hull
Los coeficientes hidrodinámicos MMG describen el comportamiento dinámico del buque en respuesta a los movimientos y a las acciones de mando. Permiten modelar las fuerzas y momentos que actúan sobre el casco según los tres movimientos principales: longitudinal (surge), lateral (sway) y rotación (yaw), además del balance (roll). Estos coeficientes se determinan generalmente a partir de ensayos en canal o de modelos empíricos, y son esenciales para simular correctamente la maniobrabilidad del buque.
Estos coeficientes no se pueden modificar; proceden de la literatura o se calculan según el tipo de buque elegido en la sección *General*.

- X - Surge (desplazamiento longitudinal)
- Y - Sway (desplazamiento lateral)
- N - Yaw (rotación/guiñada)
- K - Roll (balance/escora)

## Sail
 
- Sail Number: Corresponde al número de dispositivos de propulsión auxiliar instalados en el buque. 
- Sail Type: El tipo de aparejo utilizado. P. ej.: Rotor.
- Sail Size: El tamaño del/de los aparejo(s), es decir, sus dimensiones principales (altura/diámetro o altura/anchura). P. ej. para un rotor: 18x3. Unidad: m.
- Sail n°X: La posición del/de los aparejo(s) en el buque. X, Y y Z, Unidad: m.

## GPS

- GPS: Marque la casilla si el buque tiene recepción GPS.

## Depth sounder

- Depth sounder: Marque la casilla si el buque tiene sonda de profundidad.
- Max depth: La profundidad máxima que puede medir la sonda. Unidad: m.

## RoT

- RoT: Marque la casilla si el buque puede medir su velocidad de giro.

## Light
Esta sección no se puede modificar. Simplemente indica, en el sistema de referencia del barco, el número de focos/luces que tiene el barco y sus posiciones respectivas, para los escenarios nocturnos.

- Light number: Número total de luces del buque.
- Light n°X: Posición en el buque. X, Y y Z, Unidad: m.
