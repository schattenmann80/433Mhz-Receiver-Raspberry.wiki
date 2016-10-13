## Beschreibung
Mittels FEHM Befehle senden und mit receiver an einem anderen RaspberryPi empfangen und an einem GPIO ausgeben.

# Sender
## FEHM Einrichten
- FEHM Installieren (wie das geht müsst ihr euch selber zusammensuchen)
- **WiringPi und RC-Switch Runterladen:**
    Dazu muss man folgende Befehle in die Konsole eingeben 

    `git clone git://git.drogon.net/wiringPi`

    `cd wiringPi`

    `sudo ./build`

    `git clone https://github.com/r10r/rcswitch-pi.git`

    `cd rcswitch-pi`

    `sudo make`

    `sudo mv send /usr/bin/send`

    `sudo chown root:root /usr/bin/send`

    `sudo chmod u+s /usr/bin/send`
- **Sender Anschließen** Dazu muss man folgende Pins verwenden

  GND => Pin 6 GND

  DATA => GPIO 17

  VCC => 5 V

- **FEHM Einrichten** Dazu müssen folgende Befehle in der FEHM Consolle eingegeben werden
