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

- **FEHM Einrichten** Dazu müssen folgende Befehle in der FEHM Consolle eingegeben werden. 
<br>Fehlder mit [] Klammern müssen selber bennant werden. D.H aus [Eigener Name1] wird z.b Taster. Dann muss aber überall wo [Eigener Name1] steht auch Taster stehen.

  `define [Eigener Name1] dummy`

  `attr [Eigener Name1] setList state:[Eigener Name2]`

  `attr [Eigener Name1] room [Eigener Raumname]`

  `attr [Eigener Name1] webCmd [Eigener Name2]`

  `define [Eigener Name3] notify [Eigener Name1].* {system("/usr/bin/send [5 Stellige Binärzahl z.b 11010] [Zahl zwischen 1 und 4] [0 oder 1] &")}`

- **Senden**

  Jetzt kann man unter [Eigener Raumname] senden.

# Empfänger:
## Installation
  - Downloade und builde wiringPI
    - ```git clone git://git.drogon.net/wiringPi```
    - ```cd wiringPi```
    - ```sudo ./build```
  
  - Downloade dieses Repository:
    - ```cd /home/pi```
    - ```git clone --recursive https://github.com/schattenmann80/433Mhz-Receiver-Raspberry.git```
    - ```cd 433Mhz-Receiver-Raspberry```
    - ```sudo make```
  - Hardware installation:
    - Empfänger (Receiver) Dateneingang ist pin 2 unter dem WiringPi layout (GIPO 27 bei normalem Layout)
    - Der Ausgangspin ist auswählbar duch das Kommandozeilen Argument ([Nach WiringPi Layout](https://projects.drogon.net/raspberry-pi/wiringpi/pins/))

## Einrichten und benutzen
- Starte das Receiver-Programm im "lausch" Modus beim empfänger Raspberry mit dem Befehl<br>
  `sudo ./receiver -l`
- Sende einen Befehl vom Sende Raspberry.
- Jetzt sollte beim Empfänger eine Nachricht angekommen sein. Merke dir den **Message Code**
- Beende den Receiver mit Strg und c
- Starte den Receiver mit dem Befehl `sudo ./receiver [Ausgangspin] [Message Code]`
- Jetzt sollte der [Ausgangspin] für 500 ms auf High gehen wenn man beim Sender die Nachricht sendet

## Autostart
Es gibt die möglichkeit dem receiver (Empfänger) bei jedem systemstart mitzustarten.
 - Dazu muss in der Datei init der pin und der message code hinterlegt werden.<br>
    Öffne mit einem text editor die Datei init und trage in die erste Zeile den Outputpin ein
    und in die zweite Zeile den message Code dann speichere es.
 - Jetzt muss noch die nachfolgende Zeile in die Datei /etc/rc.local oberhalb vor "exit(o)" eingetragen werden. <br>
    `/home/pi/433Mhz-Receiver-Raspberry/receiver -s &`

## Schaltzeit und Ausgangspin ändern
- öffne dazu die datei receiver.cpp mit einem Texteditor

### Pin ändern
- In Zeile 89 sollte `int PIN = 2;` stehen. Hier muss die 2 durch die gewünschte Pinnummer ersetzt werden
- Weiter mit Schritt Kompilieren

### Schaltzeit ändern
- In Zeile 43 sollte `delay (500);` stehen. Hier muss die 500 durch einen anderen Wert in milisekunden ersetzt werden.
- Weiter mit Schritt Kompilieren

### Erneut Kompilieren
- Damit die Änderungen wirksam werden muss der Code noch Kompiliert werden.
- Dazu muss der Befehl `sudo make` eingegeben werden. Danach sollten alle Änderungen wirksam sein.
