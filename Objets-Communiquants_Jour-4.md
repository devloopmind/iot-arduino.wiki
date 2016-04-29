## Project - User case

Récupérer l'instruction donnée par la RC pour analyser le déplacement d'une entité

## Premier test : Test de notre servomoteur

Utilisation du TP 2.6 (branchement + programme de base)

![](https://github.com/devloopmind/iot-arduino/blob/master/montage-servo.png)

## Antenne récepteur

- Ajout d'une antenne récepteur à l'Arduino
![](https://github.com/devloopmind/iot-arduino/blob/master/antenne-recepteur.png)

Notre récepteur comporte 3 prises à 3 canaux :
- CH1
- CH2
- BATT

Branchement vers l'Arduino :
- La RC et l'antenne récepteur sont couplés grâce à deux puces ayant le même numéro de couplage
- Un cable part de CH1 vers le pin 7 de l'Arduino
- Un cable part de CH2 vers le 