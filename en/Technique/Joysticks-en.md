[Français](Joysticks) · **English** · [Español](Joysticks-es)

# Joystick calibration

The *Settings* menu lets you calibrate the joysticks that control the wheel, the starboard/port engines and the bow thrusters.

<img src="images/technique/joystick.png" width="600">

- rpi_event_id: Only used when BC-SOMOS runs on an RPI5; the libevdev-dev library is used to read joystick inputs. Run "*evtest*" to list the available inputs, and enter the desired ID in this field.
- xxxx_channel: The axis used for this input.
- xxxx_rangeMin: Using *evtest*, move the lever/joystick to its minimum and enter the reading here.
- xxxx_rangeMax: Using *evtest*, move the lever/joystick to its maximum and enter the reading here.
- xxxx_rangeCenter: Using *evtest*, move the lever/joystick to its middle position and enter the reading here.
- invert_port: If set to 1, the axis is inverted.
