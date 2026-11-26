
# Système Embarqué Biomédical IoT : Monitoring Physiologique, Diagnostic Matériel et Alerte Temps Réel

Ce projet met en œuvre une architecture IoT distribuée autour de **trois cartes ESP32** et d'un **Raspberry Pi 4** (hébergeant un broker MQTT Mosquitto et Node-RED). Le système mesure en temps réel la fréquence cardiaque (BPM), la saturation en oxygène ($SpO_2$) et l'accélération d'un patient (détection de chute/choc), diagnostique l'état matériel du bus I2C en continu, et déclenche une alarme sonore et visuelle acquittable physiquement.

<img width="720" height="960" alt="alarm" src="https://github.com/user-attachments/assets/2d2e3ea0-f46f-481a-ac74-63e97dd0dbf6" />
<img width="960" height="720" alt="pilotage" src="https://github.com/user-attachments/assets/1e561d44-95f3-4577-8442-487e985e0eb6" />

---

## 1. Aperçu du Projet (Project Overview)

Notre système repose sur la séparation des responsabilités entre trois nœuds embarqués communicant via **I2C** et **Wi-Fi (MQTT)** :

1. **Nœud Principal (ESP32 #1 — Esclave I2C `0x55` & Émetteur MQTT) :** Lit chaque seconde les capteurs biomédicaux (**MAX30102** et **MPU6050**) sur un bus I2C secondaire (`IO25`/`IO26`), vérifie en permanence leur présence matérielle et publie les mesures ainsi qu'un code d'état vers le Raspberry Pi.
2. **Nœud de Diagnostic (ESP32 #2 — Maître I2C) :** Interroge périodiquement l'ESP32 #1 via le bus I2C principal (`IO21`/`IO22`) pour superviser la santé matérielle et réseau du système (codes d'erreur `0` à `10`, déconnexion de capteur, coupure du bus I2C) indépendamment du réseau Wi-Fi.
3. **Nœud de Pilotage (ESP32 #3 — Actionneur & Acquittement MQTT) :** Écoute les ordres d'alerte émis par Node-RED (`esp32/alarme/commande`), déclenche une sirène modulée (**buzzer GT520**) et une **LED d'alerte**, et permet à un opérateur d'acquitter l'alarme via un **bouton poussoir physique** (`esp32/alarme/command`).
4. **Serveur Central (Raspberry Pi 4 — Broker Mosquitto + Node-RED Dashboard 2.0) :** Centralise les flux MQTT, affiche les courbes et jauges en temps réel, archive les mesures au format CSV, évalue les seuils cliniques/physiques et pilote l'alarme à distance.
<img width="805" height="637" alt="Capture d&#39;écran 2026-11-25 183848" src="https://github.com/user-attachments/assets/951157fd-61dc-4e64-b934-63e1ac62583f" />
<img width="1920" height="1080" alt="Architecture IoT biomédicale" src="https://github.com/user-attachments/assets/99c1e1f6-f0d7-435d-b6c9-ba034c267b51" />

