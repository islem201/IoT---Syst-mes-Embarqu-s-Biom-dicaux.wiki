## 2. Prérequis et Références (Prerequisites & References)

Pour reproduire ce projet, les outils et tutoriels suivants ont été utilisés :

* **Environnement ESP32 (Arduino IDE) :** [Installation de la carte ESP32 sur Arduino IDE (Random Nerd Tutorials)](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)
* **Communication MQTT sur ESP32 :** [ESP32 MQTT Publish/Subscribe avec Arduino IDE (Random Nerd Tutorials)](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
* **Installation de Node-RED et Mosquitto sur Raspberry Pi :** [Guide officiel d'installation Node-RED sur Raspberry Pi](https://nodered.org/docs/getting-started/raspberrypi)
* **Interface graphique Node-RED :** Module `@flowfuse/node-red-dashboard` (Dashboard 2.0) installé via la palette Node-RED.
* **Outil de visualisation des topics :** [MQTT Explorer](http://mqtt-explorer.com/)
* **Bibliothèques Arduino utilisées :**
  * `PubSubClient` (par Nick O'Leary) — Client MQTT
  * `DFRobot_BloodOxygen_S` — Gestion de l'oxymètre MAX30102
  * `Adafruit MPU6050`, `Adafruit Unified Sensor`, `Adafruit BusIO` — Gestion de l'accéléromètre/gyroscope