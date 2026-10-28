[Français](NmeaBC) · **English** · [Español](NmeaBC-es)

# NMEA messaging

This page lists the NMEA senders/consumers and the available messages. For more information on the NMEA protocol: [NMEA spec](https://en.wikipedia.org/wiki/NMEA_0183)
The NMEA standard used here is NMEA-0183.

# Senders/Consumers

Within the simulator, NMEA messages are carried in UDP frames. IP addresses and ports can be configured in the Bridge-Command (BC) settings.

- Bridge-Command sends and consumes NMEA messages: *viewC*
- Conning-SOMOS consumes NMEA messages: *conning*
- OpenCPN sends and consumes NMEA messages: *openplotter*

# Available messages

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

Each message is defined here: https://receiverhelp.trimble.com/alloy-gnss/en-us/NMEA-0183messages_MessageOverview.html
