## 8. Résolution des Problèmes et Améliorations du Système

### 8.1. Problèmes Corrigés

* **Remontée des codes d'erreur I2C (`Code 2`, `3` et `8`) :** Sur l'ESP32 Esclave (`0x55`), `Wire.write()` dans `onRequest()` ne chargeait pas le tampon d'émission assez vite et un timeout de `100 ms` côté Maître coupait la lecture pendant les envois MQTT. L'ajout de `Wire.slaveWrite()` à chaque mise à jour de `errorCode` et l'augmentation du timeout Maître à `500 ms` ont fiabilisé le diagnostic.
* **Blocage de l'erreur `3` (MPU6050) après coupure :** Au redémarrage matériel, le MPU6050 repasse en mode veille (`SLEEP = 1`) tout en répondant sur le bus I2C. La fonction `initMPU6050()` force désormais `mpu.enableSleep(false)` et réactive le mode *I2C Bypass* dès qu'une lecture nulle est détectée, permettant un retour automatique à `0`.
* **Valeurs `-1` intermittentes sur le MAX30102 :** Le calcul interne du BPM et de la $\text{SpO}_2$ s'effectuant sur des fenêtres glissantes distinctes, un mécanisme de maintien de la dernière mesure valide (*Sample & Hold*) a été ajouté, avec réinitialisation à `-1` uniquement après 5 secondes consécutives sans doigt.
* **Droits d'écriture CSV sur Raspberry Pi :** L'erreur `EACCES` sur `/home/pi/sante` a été corrigée en basculant le stockage vers `/tmp/sante` (accessible en écriture par le service Node-RED) et en passant l'échantillonnage à `1000 ms` (1 ligne/seconde).

---

### 8.2. Comparatif des Deux Versions Node-RED

| Critère | Version 1 (Simplifiée) | Version 2 (Finale) |
| :--- | :--- | :--- |
| **Interface** | Widgets standards (`ui-gauge`, `ui-chart`, `ui-table`) répartis sur plusieurs onglets de test. | Flux unique et vue unifiée (`ui-template`) avec bandeau d'état dynamique et statut de connexion. |
| **Seuils d'alarme** | Valeurs fixes codées en dur dans le script JavaScript. | Formulaire interactif permettant de modifier les seuils à chaud avec sauvegarde persistante (`seuils.json`). |
| **Gestion de l'alarme** | Déclenchement simple `ON` / `OFF`. | Machine à états (`wait`, `normal`, `alarm`, `silenced`), mise en silence temporaire (*snooze*), détection de perte réseau et bouton de test 5 s. |
| **Bouton ESP32 #3** | Acquittement de l'alarme uniquement. | **1 appui :** coupe l'alarme ; **2 appuis rapides (< 700 ms) :** démarre ou arrête l'enregistrement CSV. |
| **Export des données** | Tableau web des 15 dernières lignes et fichier CSV unique. | Création d'un fichier CSV horodaté par session et téléchargement direct en un clic via `GET /sante/export`. |

---

### 8.3. Perspectives d'Amélioration

1. **Traitement du signal :** Implémenter un filtrage numérique passe-bande directement sur l'ESP32 pour réduire l'impact des mouvements du doigt sur la mesure cardiaque.
2. **Sécurité réseau :** Activer le chiffrement TLS (port `8883`) et l'authentification sur le broker Mosquitto ainsi que le protocole HTTPS sur Node-RED.
3. **Autonomie matérielle :** Alimenter le nœud capteur sur batterie LiPo avec mode basse consommation (*Light Sleep*) entre deux mesures.
4. **Base de données :** Remplacer les fichiers CSV par un stockage sous **InfluxDB** couplé à **Grafana** pour l'analyse historique longue durée.