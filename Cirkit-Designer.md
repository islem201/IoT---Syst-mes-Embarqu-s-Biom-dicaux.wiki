## 5. Schémas Électriques et Câblage (Schematics)

L'ensemble du montage matériel a été modélisé sous **Cirkit Designer** avant l'assemblage physique.


<img width="727" height="463" alt="Capture d&#39;écran 2026-11-25 175931" src="https://github.com/user-attachments/assets/98e7a0b5-3f07-4815-85d3-4c4656abc92f" />


### Tableau récapitulatif des connexions

#### A. Nœud Principal (ESP32 #1 — Slave I2C `0x55`)
* **Bus I2C Capteurs (`I2C_2` sur `IO25` / `IO26`) :** Le MAX30102 (interrupteur placé sur `I2C`) et le MPU6050 partagent le même bus en parallèle/chaîné :
  * `3V3` $\rightarrow$ `VCC` (MPU6050) et `+` (MAX30102)
  * `GND` $\rightarrow$ `GND` (MPU6050) et `-` (MAX30102)
  * `GPIO 25 (SDA)` $\rightarrow$ `SDA` (MPU6050) et `D/T` (MAX30102)
  * `GPIO 26 (SCL)` $\rightarrow$ `SCL` (MPU6050) et `C/R` (MAX30102)

#### B. Liaison Inter-ESP32 (ESP32 #1 Slave $\longleftrightarrow$ ESP32 #2 Master Diagnostic)
* `ESP32 #1 GPIO 21 (SDA)` $\longleftrightarrow$ `ESP32 #2 GPIO 21 (SDA)`
* `ESP32 #1 GPIO 22 (SCL)` $\longleftrightarrow$ `ESP32 #2 GPIO 22 (SCL)`
* `ESP32 #1 GND` $\longleftrightarrow$ `ESP32 #2 GND` *(masse commune indispensable)*

#### C. Nœud de Pilotage & Alarme (ESP32 #3)
* **LED Rouge :** `GPIO 25` $\rightarrow$ Résistance $220\,\Omega$ $\rightarrow$ Anode (`+`) | Cathode (`-`) $\rightarrow$ `GND`
* **Bouton poussoir :** Une broche sur `GPIO 26`, broche opposée sur `GND` (résistance interne `INPUT_PULLUP` activée)
* **Buzzer GT520 :** Broche `S` $\rightarrow$ `GPIO 27` | Broche `+` $\rightarrow$ `3V3` (ou `VIN`) | Broche `-` $\rightarrow$ `GND`