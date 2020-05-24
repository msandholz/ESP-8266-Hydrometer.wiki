# Welcome to the ESP8266-Hygrometer wiki!


### What do you need:
1. ESP-8266 nodemcu                                                  = 4,95 €
2. DS18B20 1-wire tempsensor                                         = 1,60 € (5 pc. = 7,99 €)
3. micro switch
4. GY-521 MPU-6050 3-Axis-Gyroskop                                   = 1,36 € (5 pc. = 6,79 €)
5. Resistors: 4k7 Ohm, 220k Ohm, 330 Ohm                             = 0,30 €
6. Breadboard 3x4cm
7. TP4056 Micro USB 5V 1A Lithium Li - Ion Batterie Charger Modul    = 1,00 € (5 pc. = 4,99 €)
8. 18650 LiIo Cell(z.B. Panasonic NCR18650B)                         = 6,00 € (2 pc. = 11,99 €)
9. Geo-Caching XXL Petling (Size: Micro)                             = 0,80 € (20 pc. = 15,90 €) 
                                                                     ============================
                                                                     Summe: 23,21 €

### How to assemble the electronics: 
http://www.ispindel.de/docs/iSpindelbreadboard.html

### Schaltplan:
http://www.ispindel.de/docs/Schaltplan.html

![](msandholz/ESP-8266-Hygrometer/DS18S20.png)

### 3D-Schlitten: 
https://www.thingiverse.com/search?q=iSpindel&type=things&sort=relevant
https://github.com/universam1/iSpindel/tree/master/drawer

### Firmware: Flashen über USB
1. Download und Starten von NodeMCU-Flasher (https://www.az-delivery.de/blogs/azdelivery-blog-fur-arduino-und-raspberry-pi/nodemcu-flash-tool)
2. neuestes Release aus /bin Folder downloaden (Wichtig: Download "button" wählen um die Datei korrekt herunterzuladen)
3. COM Port den Wemos auswählen
4. Tab Config als erste Datei die .bin auswählen
5. Tab Flashen klicken, Fortschrittsbalken ist zu sehen
6. Nach erfolgreichem Flash RESET Taste drücken

Evtl. über Serial Monitor (bsp. Arduino IDE) die Statusmeldungen sehen.
Der Config Mode ist aktiv wenn die LED im 1s Rhythmus blinkt. Man kann ihn beenden über Link im Portal oder über Timeout 5min.

### iSpindel konfigurieren
1. Smartphone mit WLAN SSID "iSpindel" verbinden.
2. Im Browser die IP-Adresse 192.168.4.1 eingeben. 

### iSpindel kalibrieren
1. Video: https://www.youtube.com/watch?v=rOPJougaV9o
2. Anleitung auf www.ispindel.de: http://www.ispindel.de/docs/Kalibrierung.html

1. iSpindel einschalten und 3-4 mal die Reset-Taste drücken
2. Smartphone mit WLAN SSID "iSpindel" verbinden.
3. Im Browser die IP-Adresse 192.168.4.1 eingeben.

