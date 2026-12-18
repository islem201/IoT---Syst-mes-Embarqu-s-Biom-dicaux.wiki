
## Sommaire
1. [Vue d'ensemble & Cas d'usage](#1-vue-densemble--cas-dusage)
2. [Architecture globale du système](#2-architecture-globale-du-système)
   - [2.1 Architecture matérielle et réseau](#21-architecture-matérielle-et-réseau)
   - [2.2 Architecture logicielle en couches](#22-architecture-logicielle-en-couches)
   - [2.3 Contrat MQTT complet](#23-contrat-mqtt-complet)
3. [Matériel et schémas de câblage](#3-matériel-et-schémas-de-câblage)
4. [Pipeline de données et IA embarquée (Edge Impulse)](#4-pipeline-de-données-et-ia-embarquée-edge-impulse)
5. [Orchestration & Machine à états (Node-RED)](#5-orchestration--machine-à-états-node-red)
6. [Scénario de fonctionnement complet](#6-scénario-de-fonctionnement-complet)
7. [Optimisation embarquée & Résultats](#7-optimisation-embarquée--résultats)
8. [Résilience, diagnostic et sécurité](#8-résilience-diagnostic-et-sécurité)
9. [Difficultés rencontrées et solutions](#9-difficultés-rencontrées-et-solutions)
10. [Limites du prototype et perspectives d'évolution](#10-limites-du-prototype-et-perspectives-dévolution)
11. [Équipe & Références](#11-équipe--références)

---

## 1. Vue d'ensemble & Cas d'usage

Ce projet répond à deux enjeux majeurs du suivi à domicile : **l'inobservance thérapeutique** (oubli ou retard de prise) et **l'erreur de médicament**. Le pilulier est constitué d'**une seule boîte unique** contenant l'ensemble des médicaments, et assure une boucle complète en 4 étapes :

1. **Mesurer & Classifier** les constantes cardio-respiratoires (`BPM`, `SpO2`) en continu via le capteur optique `DFRobot_BloodOxygen_S` (MAX30102) et un modèle Edge Impulse embarqué.
2. **Alerter** l'utilisateur (alarme physique ESP32 + tableau de bord) en cas d'anomalie détectée ou à l'échéance d'un rappel programmé dans Node-RED.
3. **Vérifier le geste** grâce au capteur inertiel `MPU6050` qui détecte l'ouverture, le maintien ouvert ou la fermeture de la boîte.
4. **Contrôler le médicament** avec une caméra `XIAO ESP32S3 Sense` exécutant un modèle de détection d'objets **FOMO** pour reconnaître `DAFALGAN`, `Doliprane` et `PREDNISOLONE`.

| Classe MAX30102 | Seuil physiologique (démo) | Médicament suggéré | Priorité |
| :--- | :--- | :--- | :--- |
| **`hypoxie`** | `SpO2 < 94 %` | **DAFALGAN** | Critique |
| **`hypertension`** | `sys_bp ≥ 140` ou `dia_bp ≥ 90` *(simulé)* | **Doliprane** | Élevée |
| **`tachycardie`** | `BPM > 100` | **PREDNISOLONE** | Élevée |
| **`normal`** | Paramètres dans la norme | Aucun | Veille |

---

## 2. Architecture globale du système

### 2.1 Architecture matérielle et réseau

Le système repose sur une architecture **distribuée en étoile** : **4 microcontrôleurs ESP32 indépendants** communiquent en Wi-Fi (`iot`) avec un **broker MQTT Mosquitto** hébergé sur un **Raspberry Pi (`172.18.32.42:1883`)**. Ce découpage évite toute collision de symboles entre les différentes bibliothèques Arduino Edge Impulse (`run_classifier`, macros `EI_CLASSIFIER_*`).

```mermaid
flowchart LR
    subgraph EDGE["Couche Edge (4 nœuds ESP32 indépendants)"]
        direction TB
        N1["<b>Carte 1 : FireBeetle ESP32</b><br/>Capteur MPU6050 (I2C 0x68/0x69)<br/>Modèle TinyML : état du pilulier"]
        N2["<b>Carte 2 : FireBeetle ESP32</b><br/>DFRobot BloodOxygen_S / MAX30102 (I2C 0x57)<br/>Modèle TinyML : classification vitale"]
        N3["<b>Carte 3 : XIAO ESP32S3 Sense</b><br/>Caméra OV2640 + PSRAM<br/>Modèle TinyML FOMO : médicaments"]
        N4["<b>Carte 4 : ESP32 Alarme</b><br/>Buzzer / LED + Bouton physique<br/>Acquittement local"]
    end

    subgraph RPI["Raspberry Pi — 172.18.32.42"]
        direction TB
        MQTT[("<b>Broker Mosquitto</b><br/>Port 1883 (TCP)")]
        NR["<b>Node-RED</b><br/>Machine à états + Timer<br/>Historique CSV"]
        DB["<b>Dashboard 2.0</b><br/>Supervision temps réel<br/>5 pages cliniques"]
        MQTT <--> NR
        NR <--> DB
    end

    USER(["Utilisateur / Soignant<br/>Navigateur Web"])

    N1 -- "Publish: esp32/sante/mpu6050/etat" --> MQTT
    N2 -- "Publish: esp32/sante/max30102/*" --> MQTT
    MQTT -- "Subscribe: .../tension" --> N2
    N3 -- "Publish: esp32/sante/medicaments<br/>& camera/image" --> MQTT
    MQTT -- "Subscribe: esp32/alarme/commande" --> N4
    N4 -- "Publish: esp32/alarme/etat<br/>& command" --> MQTT
    DB <--> USER
    N3 -. "Flux MJPEG HTTP :81/stream (optionnel)" .-> USER
```

### 2.2 Architecture logicielle en couches

```mermaid
flowchart TB
    L4["<b>Couche Présentation (Node-RED Dashboard 2.0)</b><br/>Vue d'ensemble | Biomédical & IA | Caméra Live FOMO | Pilulier & Alarme | Historique CSV"]
    L3["<b>Couche Orchestration & Règles métier (Node-RED Flows)</b><br/>Simulateur de temps | Priorisation des alertes | Vérification croisée MPU + Caméra | Watchdog"]
    L2["<b>Couche Transport & Messaging (Wi-Fi + MQTT Mosquitto)</b><br/>Topics hiérarchiques esp32/sante/* & esp32/alarme/* | Messages retained | LWT (Last Will)"]
    L1["<b>Couche Acquisition & Inférence Embarquée (TinyML sur ESP32)</b><br/>MPU6050 (MLP/CNN) | MAX30102 (StandardScaler + Dense int8) | Caméra (FOMO MobileNetV2)"]

    L4 <--> L3
    L3 <--> L2
    L2 <--> L1
```

### 2.3 Contrat MQTT complet

| Nœud | Topic | Sens | Rétention | Payload / Format |
| :--- | :--- | :--- | :---: | :--- |
| **MPU6050** | `esp32/sante/mpu6050/etat` | Pub | Oui | `ouverture` \| `fermeture` \| `maintenue ouvert` \| `maintenue fermet` |
| **MAX30102** | `esp32/sante/max30102/online` | Pub (LWT) | Oui | `1` (en ligne) \| `0` (déconnexion brutale) |
| **MAX30102** | `esp32/sante/max30102/doigt` | Pub | Oui | `present` \| `absent` |
| **MAX30102** | `esp32/sante/max30102/etat` | Pub | Oui | `normal` \| `hypoxie` \| `tachycardie` \| `hypertension` |
| **MAX30102** | `esp32/sante/max30102/bpm` | Pub | Oui | Entier (ex. `74`) |
| **MAX30102** | `esp32/sante/max30102/spo2` | Pub | Oui | Entier % (ex. `98`) |
| **MAX30102** | `esp32/sante/max30102/sys_bp` | Pub | Oui | Entier mmHg (ex. `120`) |
| **MAX30102** | `esp32/sante/max30102/dia_bp` | Pub | Oui | Entier mmHg (ex. `80`) |
| **MAX30102** | `esp32/sante/max30102/confiance` | Pub | Oui | Flottant % (ex. `99.4`) |
| **MAX30102** | `esp32/sante/max30102/json` | Pub | Oui | `{"classe":"normal","bpm":74,"spo2":98,"sys_bp":120,"dia_bp":80,"confiance":99.4}` |
| **MAX30102** | `esp32/sante/max30102/tension` | Sub | Non | Commande : `"150,95"` ou `"reset"` |
| **Caméra S3** | `esp32/sante/medicaments` | Pub | Non | JSON (`inf_ms`, `fps`, `dist`, `thr`, `total`, `counts`, `dets`) |
| **Caméra S3** | `esp32/sante/camera/image` | Pub | Non | Image JPEG (binaire ou base64) |
| **Alarme** | `esp32/alarme/commande` | Sub | Non | `"ON"` \| `"OFF"` |
| **Alarme** | `esp32/alarme/etat` | Pub | Oui | `"ACTIVE"` \| `"VEILLE"` \| `"ACQUITTEE"` \| `"HORS_LIGNE"` |
| **Alarme** | `esp32/alarme/command` | Pub | Non | `"on"` \| `"off"` (bouton physique) |

---

## 3. Matériel et schémas de câblage

Sur les cartes **DFRobot FireBeetle ESP32**, les broches I2C partagent les sérigraphies **`D/T`** et **`C/R`**. Chaque capteur dispose de son **propre bus I2C physique** sur sa carte dédiée (ne pas relier deux ESP32 ensemble sur SDA/SCL).

```text
  FireBeetle ESP32 (Carte 2)          DFRobot BloodOxygen_S (MAX30102 - 0x57)
 ┌───────────────────────────┐       ┌──────────────────────────────────────┐
 │  3V3                      ├──────►│  VCC / VIN (3.3 V)                   │
 │  GND                      ├──────►│  GND                                 │
 │  D/T (GPIO 21 - SDA)      ├──────►│  SDA                                 │
 │  C/R (GPIO 22 - SCL)      ├──────►│  SCL                                 │
 └───────────────────────────┘       └──────────────────────────────────────┘

  FireBeetle ESP32 (Carte 1)          MPU6050 (0x68 / 0x69)
 ┌───────────────────────────┐       ┌──────────────────────────────────────┐
 │  3V3                      ├──────►│  VCC                                 │
 │  GND                      ├──────►│  GND                                 │
 │  D/T (GPIO 21 - SDA)      ├──────►│  SDA                                 │
 │  C/R (GPIO 22 - SCL)      ├──────►│  SCL                                 │
 └───────────────────────────┘       └──────────────────────────────────────┘
```

| Carte | Client ID MQTT unique | Bibliothèques Arduino principales |
| :--- | :--- | :--- |
| **Carte 1 — MPU6050** | `FireBeetle_MPU6050_XXXX` | `PubSubClient`, `Wire`, `mpu6050_inferencing.h` |
| **Carte 2 — MAX30102** | `FireBeetle_MAX30102_XXXX` | `PubSubClient`, `Wire`, `DFRobot_BloodOxygen_S`, `MAX30102_inferencing.h` |
| **Carte 3 — Caméra S3** | Client dédié XIAO S3 | `esp_camera`, `PubSubClient`, modèle FOMO Edge Impulse |
| **Carte 4 — Alarme** | Client dédié Alarme | `PubSubClient` |

---

## 4. Pipeline de données et IA embarquée (Edge Impulse)

Le modèle de classification biomédicale (`ei-max30102-arduino-1.0.1-impulse-#1`) traite un jeu de données équilibré de **6 000 échantillons** (1 500 par classe), découpé en **4 786 échantillons d'entraînement (80 %)** et **1 214 échantillons de test (20 %)**.

```mermaid
flowchart LR
    A["<b>Jeu de données CSV</b><br/>6 000 échantillons<br/>(4 786 train / 1 214 test)"]
    B["<b>Raw Data</b><br/>4 features :<br/>heart_rate, spo2,<br/>sys_bp, dia_bp"]
    C["<b>StandardScaler</b><br/>Normalisation intégrée<br/>(moyenne 0, écart-type 1)"]
    D["<b>Réseau Dense (MLP)</b><br/>Input (4)<br/>→ Dense (32)<br/>→ Dense (16)<br/>→ Output (4)"]
    E["<b>Quantization int8</b><br/>~1 ms inférence<br/>~1,3 Ko RAM<br/>~14,4 Ko Flash"]
    F["<b>Export Arduino .zip</b><br/>Embarqué sur<br/>FireBeetle Carte 2"]

    A --> B --> C --> D --> E --> F
```

* **Pourquoi `StandardScaler` est indispensable** : sans normalisation, `sys_bp` (105–185) domine largement `spo2` (82–99). Le modèle ignorait presque `spo2`, faisant chuter la classe `hypoxie` à `35,3 %` de rappel.
* **Pourquoi `Dense` et non `1D Conv`** : les 4 valeurs sont des features tabulaires indépendantes, pas une série temporelle continue. Les couches convolutives (`1D Conv`, `Reshape`, `Flatten`) sont inadaptées à ce type d'entrée.
* **Hyperparamètres retenus** : `100` cycles, *Learning rate* = `0.005`, *Batch size* = `32`, *Validation set size* = `20 %`, optimiseur Adam standard.

---

## 5. Orchestration & Machine à états (Node-RED)

Node-RED centralise toute l'intelligence métier grâce à une **machine à états** stockée en contexte (`flow`) :

```mermaid
stateDiagram-v2
    [*] --> VEILLE
    VEILLE --> ALARME_PROGRAMMEE : Fin du minuteur Node-RED (ex. 5 s en démo)
    VEILLE --> ALARME_MEDICALE : MAX30102 anormal (hypoxie / hypertension / tachycardie)
    ALARME_PROGRAMMEE --> ALARME_MEDICALE : Anomalie vitale prioritaire détectée
    ALARME_PROGRAMMEE --> BOITE_OUVERTE : MPU6050 = "ouverture"
    ALARME_MEDICALE --> BOITE_OUVERTE : MPU6050 = "ouverture"
    BOITE_OUVERTE --> VERIFICATION_CAM : Caméra S3 détecte un médicament
    VERIFICATION_CAM --> PRISE_VALIDEE : Bon médicament + MPU6050 "fermeture"
    VERIFICATION_CAM --> BOITE_OUVERTE : Mauvais médicament (alerte sonore maintenue)
    ALARME_PROGRAMMEE --> ACQUITTEE : Bouton physique ESP32 ou bouton Dashboard
    ALARME_MEDICALE --> ACQUITTEE : Bouton physique ESP32 ou bouton Dashboard
    PRISE_VALIDEE --> VEILLE : Journalisation CSV + reset cooldown
    ACQUITTEE --> VEILLE : Cooldown anti-rebond (ex. 10 s)
```

---

## 6. Scénario de fonctionnement complet

```mermaid
sequenceDiagram
    autonumber
    participant M as Carte 2 (MAX30102)
    participant B as Broker MQTT (RPi)
    participant NR as Node-RED
    participant A as Carte 4 (Alarme)
    participant P as Carte 1 (MPU6050)
    participant C as Carte 3 (Caméra FOMO)

    M->>B: Publish esp32/sante/max30102/etat = "hypoxie" (SpO2=90%, BPM=82)
    B->>NR: Notification anomalie vitale
    NR->>B: Publish esp32/alarme/commande = "ON"
    B->>A: Déclenche buzzer / LED
    Note over NR: Dashboard affiche :<br/>"HYPOXIE — Prendre DAFALGAN"
    P->>B: Publish esp32/sante/mpu6050/etat = "ouverture"
    B->>NR: Ouverture confirmée (chrono démarré)
    C->>B: Publish esp32/sante/medicaments (counts.DAFALGAN = 1)
    B->>NR: Concordance = CONFORME
    P->>B: Publish esp32/sante/mpu6050/etat = "fermeture"
    B->>NR: Prise validée
    NR->>B: Publish esp32/alarme/commande = "OFF"
    B->>A: Arrêt de l'alarme
```

---

## 7. Optimisation embarquée & Résultats

| Configuration testée | Normalisation | Architecture | Cycles / LR / Batch | Accuracy | Loss | Remarque |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **Essai 1 (initial)** | Aucune | `1D Conv` + `Dropout` + `Flatten` | `30` / `0.0005` / `128` | `77,2 %` | `0.50` | `hypoxie` à `35,3 %` (confondue avec `normal`) |
| **Essai 2 (optimisé)** | **`StandardScaler`** | **`Dense 32 → Dense 16`** | **`100` / `0.005` / `32`** | **Optimisée** | **Très bas** | Séparation nette des 4 classes, export `int8` |

---

## 8. Résilience, diagnostic et sécurité

* **Présence temps réel (LWT)** : `esp32/sante/max30102/online` passe automatiquement à `0` si la carte perd brutalement le Wi-Fi ou l'alimentation.
* **Watchdog capteur I2C** : vérification à chaque cycle (`checkI2CDevice(0x57)`) avec réinitialisation et reconnexion automatique du capteur dès son rebranchement.
* **Anti-rebond doigt (`MAX30102`)** : maintien de la dernière mesure valide pendant `5 s` (`MAX_CYCLES_SANS_DOIGT = 5`) pour éviter les valeurs `-1` transitoires.
* **Commandes de test Série (115200 bauds)** : `'r'` (reset capteur), `'bp 155 95'` / `'bp reset'` (tension simulée), `'test 82 90 120 80'` (validation rapide des 4 classes sans capteur).

---

## 9. Difficultés rencontrées et solutions

| Problème rencontré | Diagnostic technique | Solution appliquée |
| :--- | :--- | :--- |
| Conflit de compilation (2 modèles Edge Impulse) | Collisions de symboles `run_classifier()` et `EI_CLASSIFIER_*` | Séparation sur **2 cartes FireBeetle ESP32 dédiées** |
| `MAX30102 introuvable sur 0x57` | Inversion `SDA`/`SCL` sur la sérigraphie FireBeetle | Câblage corrigé : **`SDA → D/T (21)`**, **`SCL → C/R (22)`** |
| `PART_ID invalide` / lectures `0xFF` | Librairie SparkFun prévue pour une puce nue au lieu du module **DFRobot `BloodOxygen_S`** | Remplacement par **`DFRobot_BloodOxygen_S.h`** |
| Accuracy plafonnée à `77,2 %` | Couches `1D Conv` inadaptées + absence de normalisation | Passage à **`StandardScaler` + `Dense 32 → 16` + `LR 0.005`** |

---

## 10. Limites du prototype et perspectives d'évolution

* **Pression artérielle non mesurable par le MAX30102** : ce capteur optique PPG mesure uniquement `BPM` et `SpO2`. Dans ce prototype, `sys_bp` et `dia_bp` sont **simulées** depuis Node-RED pour tester la classe `hypertension`. *Perspective : intégrer un tensiomètre oscillométrique BLE ou un couplage ECG (`AD8232`) + PPG (temps de transit de l'onde de pouls).*
* **Absence de RTC matériel** : le suivi temporel repose sur Node-RED. *Perspective : ajout d'un module `DS3231` ou synchronisation NTP.*
* **Sécurité des communications** : MQTT fonctionne en clair sur le réseau local (`1883`). *Perspective : activation de TLS (port `8883`), authentification Mosquitto et conformité RGPD/HDS.*
* **Cadre pédagogique** : la correspondance entre anomalies et médicaments (`Doliprane`, `DAFALGAN`, `PREDNISOLONE`) est fictive et ne constitue pas une prescription médicale.

---

## 11. Équipe & Références

* **Formation** : École d'ingénieurs en e-santé — **ISIS Castres (INU Champollion – Groupe INSA)** — Promotion FIE4 (2026–2027)
* **Membres de l'équipe** : *(à compléter)*
* **Références** : Documentation *Edge Impulse Studio*, *DFRobot `DFRobot_BloodOxygen_S`*, *FlowFuse Node-RED Dashboard 2.0*, *Eclipse Mosquitto*.
