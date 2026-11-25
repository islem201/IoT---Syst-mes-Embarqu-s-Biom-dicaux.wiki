## 3. Composants Nécessaires (Parts Required)

| Composant | Référence / Modèle | Quantité | Rôle dans le système |
| :--- | :--- | :---: | :--- |
| **Microcontrôleur** | ESP32 DevKit V1 (30 broches) | 3 | Nœud Principal, Nœud Diagnostic, Nœud Pilotage |
| **Serveur IoT** | Raspberry Pi 4 Model B | 1 | Hébergement Broker Mosquitto & Node-RED |
| **Oxymètre / Cardiofréquencemètre** | DFRobot Heart Rate & Oximeter (`MAX30102`, I2C `0x57`) | 1 | Mesure du rythme cardiaque (BPM) et de la $SpO_2$ (%) |
| **Accéléromètre / Gyroscope** | Joy-it `SEN-MPU6050` (I2C `0x68`) | 1 | Détection de chute ou de choc brusque (3 axes) |
| **Module Buzzer / Haut-parleur** | Module Buzzer passif `GT520` (broches `S`, `+`, `-`) | 1 | Alarme sonore modulée (sirène 1400 Hz / 2200 Hz) |
| **LED de signalisation** | LED Rouge 5 mm | 1 | Alarme visuelle clignotante |
| **Résistance** | Résistance $220\,\Omega$ | 1 | Limitation de courant pour la LED |
| **Bouton poussoir** | Bouton poussoir tactile (4 broches) | 1 | Acquittement physique de l'alarme (`INPUT_PULLUP`) |
| **Accessoires** | Breadboards, câbles Dupont M-M / M-F, câbles USB | - | Connexions filaires et alimentation |