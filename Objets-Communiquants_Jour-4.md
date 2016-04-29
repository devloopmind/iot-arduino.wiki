## Project - User case

Récupérer l'instruction donnée par la RC pour analyser le déplacement d'une entité

## Premier test : Test de notre servomoteur

Utilisation du TP 2.6 (branchement + programme de base)

![](https://github.com/devloopmind/iot-arduino/blob/master/montage-servo.png)

## Antenne récepteur

- Ajout d'une antenne récepteur à l'Arduino
![](https://github.com/devloopmind/iot-arduino/blob/master/antenne-recepteur.png)

Notre récepteur comporte 3 prises à 3 canaux :
- CH2  0 0 0
- CH1  0 0 0
- BATT 0 0 0

Où :
- CH1 correspond à la direction du volant
- CH2 correspond à la gachette d'accélération

Branchement vers l'Arduino :
- La RC et l'antenne récepteur sont couplés grâce à deux puces ayant le même numéro de couplage (26.995 sur la photo ci-dessous)
![](https://github.com/devloopmind/iot-arduino/blob/master/puce-rc.png)
- Un câble part du canaux 1 CH1 vers le pin 6 de l'Arduino
- Un câble part du canaux 1 CH2 vers le pin 5 de l'Arduino
- Un câble + part du canaux 2 BATT vers la broche 5V
- Un câble - part du canaux 3 BATT vers la broche GND

Représentation :
- CH2  pin5 0 0
- CH1  pin6 0 0
- BATT 0 5V GND