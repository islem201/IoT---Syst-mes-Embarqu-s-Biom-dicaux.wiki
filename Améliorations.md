## 8. Résolution des Problèmes Techniques et Améliorations du Système

Le développement et les tests sur banc d'essai matériel ont mis en évidence plusieurs contraintes liées au matériel embarqué (ESP32, bus I2C, capteurs optiques et inertiels) ainsi qu'à l'environnement serveur du Raspberry Pi. Cette section détaille les anomalies rencontrées, les correctifs apportés et l'évolution architecturale de l'interface de supervision Node-RED.

---

### 8.1. Problèmes Rencontrés et Solutions Implémentées

#### A. Communication I2C Inter-ESP32 et Transmission des Codes d'Erreur (Codes 2, 3 et 8)
* **Problème initial :** Bien que la liaison physique I2C entre l'ESP32 #1 (Esclave `0x55`) et l'ESP32 #2 (Maître de diagnostic) soit fonctionnelle, le Maître affichait systématiquement `0` ou basculait en erreur de communication (`Code 8`), sans remonter les défauts détectés par l'Esclave. Deux causes matérielles ont été identifiées :
  1. Sur l'architecture ESP32, l'appel à `Wire.write()` uniquement dans l'interruption `onRequest()` ne charge pas suffisamment vite le registre FIFO matériel lors d'une lecture directe `Wire.requestFrom()`.
  2. Pendant les phases d'acquisition capteur et de publication MQTT, l'Esclave étire l'horloge I2C (*clock stretching*). Un délai d'expiration (*timeout*) de `100 ms` côté Maître interrompait la trame avant la réponse.
* **Solution mise en œuvre :**
  * Pré-chargement systématique du tampon d'émission matériel de l'Esclave via `Wire.slaveWrite(buf, 1)` à chaque mise à jour de la variable `errorCode` (`updateSlaveTxBuffer()`).
  * Augmentation du timeout I2C du Maître à `500 ms` (`Wire.setTimeOut(500)`) et ajout d'un test de présence préalable (`Wire.beginTransmission()` / `Wire.endTransmission()`) avant la lecture de l'octet d'état.

#### B. Blocage Persistant sur l'Erreur 3 (MPU6050) après Reconnexion
* **Problème initial :** Lors d'une micro-coupure d'alimentation (`VCC`) du capteur inertiel Joy-it MPU6050, l'Esclave détectait correctement des valeurs nulles sur les trois axes ($X = 0, Y = 0, Z = 0$) et remontait le `Code 3` (`ERR_SENSOR_READ`). Cependant, une fois le fil rebranché, l'erreur restait figée à `3` et ne revenait plus à l'état normal (`0`). Au redémarrage matériel, la puce MPU6050 repasse en mode veille interne (`SLEEP = 1`) tout en continuant de répondre à l'adresse I2C `0x68` ; le logiciel considérait donc le capteur comme toujours initialisé.
* **Solution mise en œuvre :**
  * Création d'une routine de réinitialisation complète `initMPU6050()` qui force la sortie du mode veille (`mpu.enableSleep(false)`), réactive le mode *I2C Bypass* (`mpu.setI2CBypass(true)`) indispensable pour conserver l'accès au capteur MAX30102 chaîné en série, et reconfigure les plages de mesure.
  * Déclenchement automatique de `initMPU6050()` dès qu'une lecture nulle ou invalide est détectée, permettant un retour immédiat à l'état `0` dès le rétablissement de la connexion.

#### C. Instabilité Transitoire (`-1`) entre le Pouls (BPM) et la Saturation ($SpO_2$)
* **Problème initial :** Le capteur DFRobot MAX30102 calculant la fréquence cardiaque et la saturation en oxygène sur deux fenêtres glissantes distinctes d'environ 4 secondes, l'interrogation toutes les `1000 ms` produisait des valeurs `-1` intermittentes sur l'un des deux paramètres alors que le doigt était correctement positionné.
* **Solution mise en œuvre :**
  * Implémentation d'un mécanisme de maintien de la dernière mesure valide (*Sample & Hold*) dans le firmware de l'ESP32 #1 : chaque paramètre (`BPM` et `SpO2`) conserve sa dernière valeur fiable tant que l'autre paramètre reste actif.
  * Ajout d'un compteur d'expiration (`compteurSansDoigt`) : si les deux mesures brutes restent simultanément à `-1` pendant 5 cycles consécutifs (5 secondes), les valeurs sont réinitialisées à `-1` pour signaler le retrait effectif du doigt.

#### D. Droits d'Écriture et Cadence d'Archivage CSV sur le Raspberry Pi
* **Problème initial :** La tentative de création du dossier d'archivage `/home/pi/sante` par Node-RED générait une erreur système `EACCES: permission denied`, l'utilisateur exécutant le service Node-RED ne disposant pas des droits d'écriture dans le répertoire personnel `/home/pi`. Par ailleurs, la cadence initiale d'écriture était limitée à une ligne par minute.
* **Solution mise en œuvre :**
  * Redirection du répertoire de stockage vers `/tmp/sante`, accessible en lecture et écriture sans restriction de droits sur le système Linux du Raspberry Pi, couplée à une route HTTP dédiée (`/sante/export`) permettant de télécharger le fichier `.csv` directement depuis le navigateur client.
  * Passage de la période d'échantillonnage de l'enregistreur CSV à `1000 ms` (1 ligne enregistrée par seconde).

---

### 8.2. Évolution de l'Interface de Supervision : Comparatif des Versions Node-RED

Au cours du projet, l'architecture logicielle côté serveur (Node-RED Dashboard 2.0) a évolué d'une première version fonctionnelle simplifiée vers une version avancée orientée exploitation clinique et maintenance.

| Critère Technique | Version 1 : Supervision Simplifiée (Prototypage) | Version 2 : Supervision Avancée & Modulaire (Finale) |
| :--- | :--- | :--- |
| **Structuration de l'interface** | Widgets standards assemblés (`ui-gauge`, `ui-chart`, `ui-table`), répartis sur plusieurs onglets de test. | Interface unifiée et épurée sur un flux unique, structurée par composants dédiés (`ui-template` Vuetify) avec bandeau d'état dynamique et indicateur de connexion temps réel. |
| **Gestion des seuils cliniques** | Seuils codés en dur dans le nœud JavaScript (`BPM < 45` ou `> 120`, `SpO2 < 92 %`, `Accél > 18 m/s²`). Toute modification nécessitait de modifier le code et de redéployer le flux. | Panneau de configuration interactif (**Seuils d'alarme**) permettant de modifier à chaud les plages physiologiques, le délai de perte de communication et la durée de mise en silence, avec validation des bornes et sauvegarde persistante dans `seuils.json`. |
| **Logique d'alarme et acquittement** | Déclenchement binaire (`ON` / `OFF`) et réarmement simple lors du retour à la normale. | Machine à états complète (`wait`, `normal`, `alarm`, `silenced`), gestion d'une temporisation de mise en silence configurable (*snooze*), détection de perte de télémétrie (*watchdog* réseau) et bouton de test sonore/visuel de 5 secondes. |
| **Interaction bouton physique (ESP32 #3)** | Fonction unique : acquittement de l'alarme par appui simple (`on` / `off`). | Détection multi-actions par logiciel : **1 appui simple** coupe immédiatement l'alarme ; **2 appuis rapides (< 700 ms)** démarrent ou arrêtent l'enregistrement CSV à distance sans passer par l'ordinateur. |
| **Archivage et export des données** | Écriture continue dans un fichier CSV unique et affichage des 15 dernières lignes dans un tableau web. | Création horodatée d'un fichier distinct par session d'enregistrement (`mesures_AAAA-MM-JJ_HH-MM-SS.csv`), compteur de lignes en direct et téléchargement direct en un clic via l'endpoint HTTP `GET /sante/export`. |

---

### 8.3. Perspectives d'Amélioration

Pour prolonger ce prototype vers un dispositif médical connecté complet, plusieurs évolutions techniques sont envisageables :

1. **Traitement du signal embarqué (Filtrage numérique) :** Remplacer le calcul de fréquence cardiaque interne du module par un filtrage passe-bande (0,5 Hz – 4 Hz) et une détection de pics adaptative directement sur l'ESP32 afin d'améliorer la robustesse face aux artefacts de mouvement.
2. **Sécurisation des échanges réseau :** Activer le chiffrement **TLS (port 8883)** et l'authentification par identifiants sur le broker Mosquitto, ainsi que le protocole **HTTPS** sur Node-RED pour garantir la confidentialité des données physiologiques transitant sur le réseau local.
3. **Autonomie énergétique et portabilité :** Intégrer une batterie LiPo 3,7 V avec circuit de gestion de charge (TP4056) et exploiter les modes basse consommation (*Light Sleep*) de l'ESP32 entre deux cycles d'acquisition afin de rendre le capteur portable par le patient.
4. **Persistance de base de données :** Remplacer l'archivage en fichiers CSV plats par une base de données orientée séries temporelles (**InfluxDB**) couplée à **Grafana** pour l'analyse historique sur de longues périodes.