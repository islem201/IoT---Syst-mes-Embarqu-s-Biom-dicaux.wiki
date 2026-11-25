## 5. Explications du Code

Tous les codes sources sont disponibles dans le dossier `/code_esp32/` du dépôt.

### 5.1. Double Bus I2C et Diagnostic Matériel (ESP32 #1 & #2)
L'ESP32 #1 utilise deux contrôleurs I2C matériels indépendants : `Wire` (en mode **Esclave `0x55`** sur `IO21/IO22`) pour répondre au Master de diagnostic, et `TwoWire(1)` (en mode **Maître** sur `IO25/IO26`) pour interroger les capteurs.

À chaque cycle de 1 seconde, la fonction `checkI2CDevice()` sonde les adresses `0x57` et `0x68`. Si un fil est débranché à chaud, `errorCode` passe immédiatement à `2` (`ERR_SENSOR_DISCONNECT`) et le Master affiche le diagnostic correspondant. Si le câble I2C inter-ESP32 est coupé, le Master détecte l'absence de réponse (`Wire.requestFrom() == 0`) et affiche le code `8` (`ERR_I2C`).

<img width="436" height="206" alt="image" src="https://github.com/user-attachments/assets/56389365-c848-44a1-bd61-a5a7e13aa3b0" />
<img width="612" height="77" alt="image" src="https://github.com/user-attachments/assets/cea6feee-574f-4105-b98e-1bb2b21a1d1c" />


```cpp
// Extrait : Détection matérielle à chaud sur l'ESP32 Slave
bool mpuPresent = checkI2CDevice(MPU6050_ADDR);
bool maxPresent = checkI2CDevice(MAX30102_ADDR);
if (!maxPresent || !mpuPresent) {
  currentError = ERR_SENSOR_DISCONNECT; // Code 2 transmis au Master
}




