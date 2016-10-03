## PCB Description
The PCB has been designed to easily connect the various elements that allow the word clock displays the time in words.

To make it more "flexible", it is possible to add other elements that you will find it in **Upgrade** section

The only essential components for the "basic" function are:

* 1x Arduino Nano
* 1x Capacitor 1mF - 25V
* 1x Resettable fuse
* 1xRTC DS3231
* 1x Rotary encoder
* 1x resistor 500 ohms - 2W
* The led strip

## Upgrade
As mentioned above, this PCB is flexible. Several options are available to improve the behavior of your Wordclock. 

### Auto Brightness
Il est possible d'ajouter une photo résistance sur l'emplacement "sensor". Après avoir activé la fonctionnalité dans le logiciel, votre horloge réglera l'intensité des LEDS automatiquement.

Cette fonctionnalité est pratique pour économiser de l'énergie et éviter de faire de votre wordclock un lampadaire lorsque la pièce est éteinte.

Les éléments nécessaires sont:

Une photo résistance
Une résistance de 10k ohms - 1/4W
Connectez la photo résistance comme ci-dessous:

------------------------------------

Photo photo résistance

-----------------------------------

### IOT
Si vous souhaitez connecter votre wordclock sur le Wifi, vous aurez la possibilité d'ajouter un ESP8266 pour gérer les communication entre votre réseau et l'Arduino.

Vous pourrez par exemple récuperer l'heure d'internet, ou afficher la température, la météo, bref toutes données provenant d'un réseau extérieur.

Note: Si vous souhaitez récupérer l'heure internet, vous pourrez bien entendu enlever le module RTC.

Les composants essentiels au fonctionnement Wifi sont:

* L' ESP8266-01
* Un régulateur de tention 3V3 (smd) <- Il est impératif d'alimenter l'ESP en 3.3Volts!
* Un MOS FET BS170
* Deux résistance de 10k ohms - 1/2W
* Une résistance de 4k7 ohms - 1/4W
* Des pins mâle 3x2
* Deux cavaliers (jumpers)
* Un condensateur de 10uF
* Un condensateur de 47uF
* Les deux condensateurs permettent une stabilité du réseau wifi.

------------------------------------

Emplacement photo ESP

-----------------------------------


En fonctionnement normal, les pins RX/TX doivent être pontée comme ci-dessous. Pour programmer l'ESP, retirez les deux cavaliers et mettez un cavalier sur SET. Votre Arduino devra être en mode Programmateur.

Sinon, montez l'ESP sur des pins femelles et faites un pont de soudure sur RX et TX. Il sera peut-être plus facile de retirer l'ESP pour le programmer hors du circuit. A vous de décider. :-)

------------------------------------

Emplacement photo RX/TX

-----------------------------------

### Plus de capteurs
Un bus I2C est disponible sur le PCB, ceci vous permet d'y ajouter tous les capteurs ou périphériques I2C.

Les éléments nécessaires sont:

Deux résistance 4k7 ohms - 1/4W
------------------------------------

Emplacement photo I2C

-----------------------------------