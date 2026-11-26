## 4. Architecture Logicielle & Explications du Code

4.1. Structure des Topics MQTT et Transfert JSON
Les données d'accélération et de gyroscope sont sérialisées au format JSON avant publication sur le broker (172.18.32.42:1883) :

| Topic MQTT | Direction | Format / Exemple de Payload | Rôle |
| :--- | :---: | :--- | :--- |
| `esp32/sante/bpm` | ESP32 #1 $\rightarrow$ RPi | `76` (entier) | Fréquence cardiaque en battements/min |
| `esp32/sante/spo2` | ESP32 #1 $\rightarrow$ RPi | `98` (entier) | Saturation en oxygène (%) |
| `esp32/mpu6050/accel` | ESP32 #1 $\rightarrow$ RPi | `{"x":0.12,"y":-0.05,"z":9.81}` | Accélération 3 axes en $m/s^2$ (JSON) |
| `esp32/diagnostic/erreur` | ESP32 #1 $\rightarrow$ RPi | `0` ou `2` (entier) | Code d'état matériel du Nœud Principal |
| `esp32/alarme/commande` | RPi $\rightarrow$ ESP32 #3 | `"ON"` | Ordre de déclenchement de la sirène et LED |
| `esp32/alarme/command` | ESP32 #3 $\rightarrow$ RPi | `"on"` / `"off"` | État du bouton physique d'acquittement |


<img width="345" height="310" alt="image" src="https://github.com/user-attachments/assets/1ab594b3-d2ae-441a-8a28-68f19eb779a3" />



4.2. Logique Non-Bloquante d'Alarme et d'Acquittement (ESP32 #3)
Sur l'ESP32 de pilotage, la génération sonore (tone() alternant 2200 Hz et 1400 Hz toutes les 250 ms) et le clignotement de la LED sont cadencés via millis() sans aucun delay() bloquant. L'appui sur le bouton IO26 est ainsi détecté instantanément pour couper l'alerte et publier l'acquittement vers Node-RED.