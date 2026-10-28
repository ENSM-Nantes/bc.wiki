[Français](Joysticks) · [English](Joysticks-en) · **Español**

# Calibración de los joysticks

Desde el menú *Settings* se pueden calibrar los joysticks que controlan el timón, los motores de estribor/babor y las hélices de proa.

<img src="images/technique/joystick.png" width="600">

- rpi_event_id: Solo se usa si BC-SOMOS se ejecuta en una RPI5; se utiliza la librería libevdev-dev para leer las entradas de los joysticks. Ejecute "*evtest*" para listar las entradas disponibles e indique en este campo el ID deseado.
- xxxx_channel: El eje utilizado para esa entrada.
- xxxx_rangeMin: Con *evtest*, coloque la palanca/joystick en el mínimo y anote aquí el valor medido.
- xxxx_rangeMax: Con *evtest*, coloque la palanca/joystick en el máximo y anote aquí el valor medido.
- xxxx_rangeCenter: Con *evtest*, coloque la palanca/joystick en la posición central y anote aquí el valor medido.
- invert_port: Si se pone a 1, el eje se invierte.
