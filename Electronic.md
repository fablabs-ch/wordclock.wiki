## PCB Description
Ce PCB a été réalisé afin de relier facilement les différents éléments qui permettent à la Wordclock d'afficher l'heure en mots.

Afin de le rendre plus "moduable", il est possible d'y ajouter d'autres éléments que vous trouverez plus bas dans cette page dans le chapitre "Upgrade"

Pour sa fonction principale, les seuls éléments essentiels sont:

* L'arduino Nano
* Le condensateur d'1mF - 25V
* Le fusible ré-armable
* Le module RTC DS3231
* L'encodeur rotatif
* La résistance de 500 ohms - 2W
* Les LED

## Upgrade
Comme cité plus haut, ce PCB est modulable, plusieurs possibilités s'offrent à vous pour améliorer le comportement de votre Wordclock. Tout ceci est bien entendu optionnel.

### Luminosité auto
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