[Français](NmeaBC) · [English](NmeaBC-en) · **Español**

# Mensajería NMEA

Aquí se definen los emisores/consumidores NMEA y los mensajes disponibles. Para más información sobre el protocolo NMEA: [Especificación NMEA](https://es.wikipedia.org/wiki/NMEA_0183)
El estándar NMEA utilizado aquí es NMEA-0183.

# Emisores/Consumidores

Dentro del simulador, los mensajes NMEA se transportan en tramas UDP. Las direcciones IP y los puertos se configuran en los parámetros de Bridge-Command (BC).

- Bridge-Command es emisor y consumidor de mensajes NMEA: *viewC*
- Conning-SOMOS es consumidor de mensajes NMEA: *conning*
- OpenCPN es emisor y consumidor de mensajes NMEA: *openplotter*

# Mensajes disponibles

- RMC: Recommended Minimum Specific Data
- ROT: Rate of Turn
- GLL: Geo Longitude Latitude
- RSA: Rudder Sensor Angle
- RPM: Rotation Per Minute
- VHW: Velocity Heading Water
- VTG: Velocity Through Ground
- HDT: Heading True North
- TTM: Tracked Target Message
- GGA: GPS Fix and Date
- ZDA: Time and date
- DTM: Datum reference
- MWV: Wind direction and speed
- MWR: Apparent wind direction and speed
- DPT: Depth

Cada mensaje está definido aquí: https://receiverhelp.trimble.com/alloy-gnss/en-us/NMEA-0183messages_MessageOverview.html
