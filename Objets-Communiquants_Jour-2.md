# Day Two

### TP 1 : Montage + Allumage de LEDs

- Calcul du temps entre deux loop :
    * Inspiré du code du sdz ( lien )
    * Leur code nous affiche 4 (micros) sur la Arduino Mega 2560 mais ce temps est le délai entre deux instructions
    * Si on déplace la mesure de tempsFin au début de la boucle et tempsDepart en fin de boucle le code nous affiche maintenant 8 ou 12 (micros)

![](https://github.com/devloopmind/iot-arduino/blob/master/TP_Feux_Tricolore.png)

### TP W1.2

- Installer le module Serial sur Python : http://pyserial.readthedocs.org/en/latest/pyserial.html

- Commande Python pour récupérer les valeurs :
    * from serial import Serial
    * serial_port = Serial(port='/dev/tty.usbmodem1411',baudrate=9600)
    * serial_port.readline()
    * serial_port.write("c")

Le programme de l’Arduino

###