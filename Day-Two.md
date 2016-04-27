# Day Two

Lien pour les drivers (MAC & Windows) de l'Arduino DDcduino UNO => [lien](http://www.wch.cn/download/CH341SER_MAC_ZIP.html)

TP 1 : Montage + Allumage de LED

Calcul du temps entre deux loop :
  inspiré du code du sdz ( lien )
  leur code nous affiche 4 (micros) sur la Arduino Mega 2560 mais ce temps est le délai entre deux instructions
  Si on déplace la mesure de tempsFin au début de la boucle et tempsDepart en fin de boucle
  le code nous affiche maintenant 8 ou 12 (micros)

TP W1.2

Installer le module Serial sur Python :
http://pyserial.readthedocs.org/en/latest/pyserial.html

Commande Python pour récupérer les valeurs :
from serial import Serial
serial_port = Serial(port='/dev/tty.usbmodem1411',baudrate=9600)
serial_port.readline()
serial_port.write("c")

Le programme de l’Arduino