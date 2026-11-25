## 5. Architecture Logicielle & Explications du Code

Tous les codes sources sont disponibles dans le dossier `/code_esp32/` du dépôt.

### 5.1. Double Bus I2C et Diagnostic Matériel (ESP32 #1 & #2)
L'ESP32 #1 utilise deux contrôleurs I2C matériels indépendants : `Wire` (en mode **Esclave `0x55`** sur `IO21/IO22`) pour répondre au Master de diagnostic, et `TwoWire(1)` (en mode **Maître** sur `IO25/IO26`) pour interroger les capteurs.

À chaque cycle de 1 seconde, la fonction `checkI2CDevice()` sonde les adresses `0x57` et `0x68`. Si un fil est débranché à chaud, `errorCode` passe immédiatement à `2` (`ERR_SENSOR_DISCONNECT`) et le Master affiche le diagnostic correspondant. Si le câble I2C inter-ESP32 est coupé, le Master détecte l'absence de réponse (`Wire.requestFrom() == 0`) et affiche le code `8` (`ERR_I2C`).

```cpp
// Extrait : Détection matérielle à chaud sur l'ESP32 Slave
bool mpuPresent = checkI2CDevice(MPU6050_ADDR);
bool maxPresent = checkI2CDevice(MAX30102_ADDR);
if (!maxPresent || !mpuPresent) {
  currentError = ERR_SENSOR_DISCONNECT; // Code 2 transmis au Master
```cpp


5.2. Structure des Topics MQTT et Transfert JSON
Les données d'accélération et de gyroscope sont sérialisées au format JSON avant publication sur le broker (172.18.32.42:1883) 👍 
<img width="596" height="589" alt="image" src="https://github.com/user-attachments/assets/cc7e390e-1390-4cb4-ae22-534651d16ee1" />



| Topic MQTT | Direction | Format / Exemple de Payload | Rôle |
| :--- | :---: | :--- | :--- |
| `esp32/sante/bpm` | ESP32 #1 $\rightarrow$ RPi | `76` (entier) | Fréquence cardiaque en battements/min |
| `esp32/sante/spo2` | ESP32 #1 $\rightarrow$ RPi | `98` (entier) | Saturation en oxygène (%) |
| `esp32/mpu6050/accel` | ESP32 #1 $\rightarrow$ RPi | `{"x":0.12,"y":-0.05,"z":9.81}` | Accélération 3 axes en $m/s^2$ (JSON) |
| `esp32/diagnostic/erreur` | ESP32 #1 $\rightarrow$ RPi | `0` ou `2` (entier) | Code d'état matériel du Nœud Principal |
| `esp32/alarme/commande` | RPi $\rightarrow$ ESP32 #3 | `"ON"` | Ordre de déclenchement de la sirène et LED |
| `esp32/alarme/command` | ESP32 #3 $\rightarrow$ RPi | `"on"` / `"off"` | État du bouton physique d'acquittement |


5.3. Logique Non-Bloquante d'Alarme et d'Acquittement (ESP32 #3)
Sur l'ESP32 de pilotage, la génération sonore (tone() alternant 2200 Hz et 1400 Hz toutes les 250 ms) et le clignotement de la LED sont cadencés via millis() sans aucun delay() bloquant. L'appui sur le bouton IO26 est ainsi détecté instantanément pour couper l'alerte et publier l'acquittement vers Node-RED.