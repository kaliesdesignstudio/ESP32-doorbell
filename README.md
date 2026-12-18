# ESP32-doorbell
A project that I made into a PCB and a more 'professional' design. 

I used JLCPCB to make the PCB for this project, and my Bambu Lab P2S for the 3D printed shell.

HOW TO MAKE:
1. Download the Gerber zip file and use the PCB service of your choice (like JLCPCB or PCBWay).
2. Download the BOM and upload to LCSC, or find components on a site of your choice
3. Download esp32_code.txt and IMPORT into Arduino IDE, edit Wifi SSID,Password,mqtt Username/Password accordingly. Download plugins.

SOLDERING INSTRUCTIONS:
1. Start with the ESP32, USB-C Connector, and CH340C. 
2. Solder Capacitors and Resistors
3. Solder AMS1117, 1N4148WS (Diode), S8050, 4 pin OLED Display, Button, and Buzzer pins/wires.
4. Test.

