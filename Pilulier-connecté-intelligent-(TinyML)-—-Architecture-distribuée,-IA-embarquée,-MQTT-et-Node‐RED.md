# Pilulier connecté intelligent : constantes vitales, geste d'ouverture et contrôle du médicament (TinyML)

**Mini-projet Systèmes Embarqués Biomédicaux, ISIS 2026 · Partie TinyML et intégration**
**Thématique choisie : observance médicamenteuse et sécurité à domicile**

Ce wiki décrit un **pilulier connecté** qui surveille les constantes d'une personne âgée, rappelle la prise de ses médicaments, vérifie que la boîte a bien été ouverte et contrôle par caméra que c'est **le bon médicament** qui est pris. Trois modèles d'intelligence artificielle tournent directement sur des cartes ESP32 (Edge Impulse), et Node-RED orchestre l'ensemble.

![Photo du prototype complet](images/01_prototype_global.jpg)

> **Cadre pédagogique.** Ce projet est un prototype d'enseignement, pas un dispositif médical. L'association entre une anomalie et un médicament (section 1.3) est **fictive** et ne constitue pas une prescription.

> **Légende.** Les passages marqués **À COMPLÉTER** attendent vos chiffres, vos captures ou vos choix réels. Supprimez cette légende et les marqueurs une fois le wiki terminé.

---

## Sommaire
1. [Vue d'ensemble & Cas d'usage](#1-vue-densemble--cas-dusage)
   - [1.1 Le problème à résoudre](#11-le-problème-à-résoudre)
   - [1.2 Fonctionnement en 4 étapes](#12-fonctionnement-en-4-étapes)
   - [1.3 Scénario de démonstration](#13-scénario-de-démonstration)
2. [Architecture globale du système](#2-architecture-globale-du-système)
   - [2.1 Architecture matérielle et réseau](#21-architecture-matérielle-et-réseau)
   - [2.2 Architecture logicielle en couches](#22-architecture-logicielle-en-couches)
   - [2.3 Contrat MQTT complet](#23-contrat-mqtt-complet)
   - [2.4 Flux de données de bout en bout](#24-flux-de-données-de-bout-en-bout)
   - [2.5 Arborescence des topics MQTT](#25-arborescence-des-topics-mqtt)
   - [2.6 Vue de déploiement](#26-vue-de-déploiement)
   - [2.7 Chaîne caméra (USB vers MQTT)](#27-chaîne-caméra-usb-vers-mqtt)
3. [Matériel et schémas de câblage](#3-matériel-et-schémas-de-câblage)
4. [Pipeline de données et IA embarquée (Edge Impulse)](#4-pipeline-de-données-et-ia-embarquée-edge-impulse)
   - [4.1 Modèle de classification vitale (MAX30102)](#41-modèle-de-classification-vitale-max30102)
   - [4.2 Modèle de détection du geste (MPU6050)](#42-modèle-de-détection-du-geste-mpu6050)
   - [4.3 Modèle de détection des médicaments (caméra)](#43-modèle-de-détection-des-médicaments-caméra)
5. [Orchestration & Machine à états (Node-RED)](#5-orchestration--machine-à-états-node-red)
   - [5.1 Machine à états](#51-machine-à-états)
   - [5.2 Logique de décision](#52-logique-de-décision)
   - [5.3 Carte d'alarme](#53-carte-dalarme)
   - [5.4 Pages du Dashboard](#54-pages-du-dashboard)
6. [Scénario de fonctionnement complet](#6-scénario-de-fonctionnement-complet)
7. [Optimisation embarquée & Résultats](#7-optimisation-embarquée--résultats)
8. [Résilience, diagnostic et sécurité](#8-résilience-diagnostic-et-sécurité)
9. [Difficultés rencontrées et solutions](#9-difficultés-rencontrées-et-solutions)
10. [Limites du prototype et perspectives d'évolution](#10-limites-du-prototype-et-perspectives-dévolution)
11. [Équipe & Références](#11-équipe--références)
12. [Annexe A : Mise en route et tests](#annexe-a--mise-en-route-et-tests)
13. [Annexe B : Glossaire](#annexe-b--glossaire)
14. [Annexe C : Où placer les images](#annexe-c--où-placer-les-images)

---

## 1. Vue d'ensemble & Cas d'usage

### 1.1 Le problème à résoudre

Ce projet répond à deux enjeux du suivi à domicile : **l'inobservance thérapeutique** (oubli ou retard de prise) et **l'erreur de médicament**.

- Selon la HAS, environ **14 millions de personnes** ont une hypertension artérielle en France, et la moitié des hypertendus traités ont une pression mal contrôlée (traitement mal suivi, trop intense ou mal adapté).
- Le traitement se prend au quotidien et à vie. Il est souvent vécu comme contraignant et parfois mal suivi.
- Après 70 ans, on prend en moyenne **5 à 7 médicaments** par personne, et près d'un quart des hospitalisations après 80 ans sont liées à la iatrogénie médicamenteuse.
- Les troubles de la mémoire figurent parmi les facteurs de risque de mauvaise prise des médicaments.
- La HAS conseille de ne pas changer de marque en cours de traitement pour limiter le risque d'erreur de prise : quand l'aspect d'un comprimé change (générique), la personne peut se tromper. Une **vérification visuelle du bon médicament** a donc un intérêt réel.

**Public visé (fictif)** : une personne âgée vivant seule, polymédiquée, suivie pour une pathologie cardiovasculaire, avec de légers troubles de la mémoire, dont un proche veut être prévenu en cas de problème.

**Problématique** : comment aider cette personne à prendre le bon médicament au bon moment, et prévenir un aidant quand quelque chose cloche ?

### 1.2 Fonctionnement en 4 étapes

Le pilulier est constitué d'**une boîte unique** contenant l'ensemble des médicaments. Il assure une boucle complète en 4 étapes :

1. **Mesurer et classifier** les constantes cardio-respiratoires (`BPM`, `SpO2`) en continu avec le capteur optique `DFRobot_BloodOxygen_S` (MAX30102) et un modèle Edge Impulse embarqué.
2. **Alerter** l'utilisateur (alarme physique sur ESP32 et tableau de bord) en cas d'anomalie détectée, ou à l'échéance d'un rappel programmé dans Node-RED.
3. **Vérifier le geste** avec le capteur inertiel `MPU6050`, qui détecte l'ouverture, le maintien ouvert ou la fermeture de la boîte.
4. **Contrôler le médicament** avec une caméra `XIAO ESP32S3 Sense` qui exécute un modèle de détection d'objets **FOMO** pour reconnaître `DAFALGAN`, `Doliprane` et `PREDNISOLONE`.

Une boîte ouverte ne prouve pas qu'un médicament a été pris : c'est la caméra qui confirme la prise et son exactitude.

```mermaid
flowchart LR
    A["1. MESURER ET CLASSIFIER<br/>MAX30102 + modèle dense<br/>BPM, SpO2"] --> B["2. ALERTER<br/>Buzzer + LED<br/>Dashboard"]
    B --> C["3. VÉRIFIER LE GESTE<br/>MPU6050<br/>ouverture / fermeture"]
    C --> D["4. CONTRÔLER LE MÉDICAMENT<br/>Caméra + FOMO"]
    D -->|"Bon médicament et boîte fermée"| E["Prise validée<br/>Journal CSV"]
    D -->|"Mauvais médicament"| B
```

### 1.3 Scénario de démonstration

Pour la démonstration, chaque classe d'anomalie est associée à un médicament « attendu » :

| Classe MAX30102 | Seuil physiologique (démo) | Médicament associé (démo) | Priorité |
| :--- | :--- | :--- | :--- |
| **`hypoxie`** | `SpO2 < 94 %` | **DAFALGAN** | Critique |
| **`hypertension`** | `sys_bp ≥ 140` ou `dia_bp ≥ 90` *(simulé)* | **Doliprane** | Élevée |
| **`tachycardie`** | `BPM > 100` | **PREDNISOLONE** | Élevée |
| **`normal`** | Paramètres dans la norme | Aucun | Veille |

> **Cette association est fictive.** Elle sert uniquement à donner trois « cibles » distinctes à la caméra et à tester la vérification croisée. Dans un vrai dispositif, le médicament à prendre est défini par l'**ordonnance** et le protocole du médecin, jamais déduit d'une mesure isolée. Les seuils ci-dessus sont des valeurs de démonstration : la HAS rappelle d'ailleurs qu'une hypertension se confirme dans la durée, pas sur une seule mesure.

---

## 2. Architecture globale du système

### 2.1 Architecture matérielle et réseau

Le système repose sur une architecture **distribuée en étoile** : **4 microcontrôleurs ESP32 indépendants** communiquent avec un **broker MQTT Mosquitto** hébergé sur un **Raspberry Pi (`172.18.32.42:1883`)**.

- Les cartes capteurs et la carte d'alarme utilisent le **Wi-Fi du TP**.
- La caméra `XIAO ESP32S3 Sense` passe par **USB série (`COM6`)** : un script relais PowerShell (**`pont_cam.ps1`**) sur le PC republie ses données dans MQTT. Cela contourne l'isolation du Wi-Fi tout en gardant un flux 100 % MQTT côté Node-RED.
- Ce découpage évite aussi toute collision de symboles entre les bibliothèques Arduino Edge Impulse (`run_classifier`, macros `EI_CLASSIFIER_*`), car chaque modèle tourne sur sa propre carte.

```mermaid
flowchart LR
    subgraph EDGE["Couche Edge (4 nœuds ESP32 indépendants)"]
        direction TB
        N1["<b>Carte 1 : FireBeetle ESP32</b><br/>Capteur MPU6050 (I2C 0x68/0x69, 100 kHz)<br/>Modèle TinyML : état du pilulier"]
        N2["<b>Carte 2 : FireBeetle ESP32</b><br/>DFRobot BloodOxygen_S / MAX30102 (I2C 0x57)<br/>Modèle TinyML : classification vitale"]
        N3["<b>Carte 3 : XIAO ESP32S3 Sense</b><br/>Caméra OV2640 + PSRAM (240×240)<br/>Modèle TinyML FOMO : médicaments"]
        N4["<b>Carte 4 : ESP32 Alarme</b><br/>Buzzer / LED + Bouton physique<br/>Acquittement local"]
    end

    PC["<b>PC Relais (PowerShell)</b><br/>pont_cam.ps1<br/>Base64 → JPEG binaire"]

    subgraph RPI["Raspberry Pi — 172.18.32.42"]
        direction TB
        MQTT[("<b>Broker Mosquitto</b><br/>Port 1883 (TCP)")]
        NR["<b>Node-RED</b><br/>Machine à états + Timer<br/>Historique CSV"]
        DB["<b>Dashboard 2.0</b><br/>Caméra Live IA + État Pilulier<br/>Supervision temps réel"]
        MQTT <--> NR
        NR <--> DB
    end

    USER(["Utilisateur / Soignant<br/>Navigateur Web"])

    N1 -- "Wi-Fi : esp32/sante/mpu6050/etat" --> MQTT
    N2 -- "Wi-Fi : esp32/sante/max30102/*" --> MQTT
    MQTT -- "Subscribe : .../tension" --> N2
    N3 -- "USB Série (COM6) : MED: / IMG:" --> PC
    PC -- "Ethernet : esp32/sante/medicaments<br/>& camera/image (JPEG binaire)" --> MQTT
    MQTT -- "Subscribe : esp32/alarme/commande" --> N4
    N4 -- "Publish : esp32/alarme/etat & command" --> MQTT
    DB <--> USER
```

### 2.2 Architecture logicielle en couches

```mermaid
flowchart TB
    L4["<b>Couche Présentation (Node-RED Dashboard 2.0)</b><br/>Vue d'ensemble | Biomédical & IA | Caméra Live IA (ui-template unique) | Pilulier & Alarme | Historique CSV"]
    L3["<b>Couche Orchestration & Règles métier (Node-RED Flows)</b><br/>Simulateur de temps | Priorisation des alertes | Vérification croisée MPU + Caméra | Context flow & Watchdog"]
    L2["<b>Couche Transport & Messaging (Wi-Fi / USB-MQTT Mosquitto)</b><br/>Topics esp32/sante/* & esp32/alarme/* | pont_cam.ps1 (COM6 → MQTT) | Messages retained | LWT"]
    L1["<b>Couche Acquisition & Inférence Embarquée (TinyML sur ESP32)</b><br/>MPU6050 (Core 1, 100 kHz, 50 Hz) | MAX30102 (StandardScaler + Dense int8) | Caméra (FOMO MobileNetV2 0.35)"]

    L4 <--> L3
    L3 <--> L2
    L2 <--> L1
```

### 2.3 Contrat MQTT complet

| Nœud | Topic | Sens | Rétention | Payload / Format |
| :--- | :--- | :--- | :---: | :--- |
| **MPU6050** | `esp32/sante/mpu6050/etat` | Pub | Oui | `ouverture` \| `fermeture` \| `maintenu ouvert` \| `maintenu fermet` (voir note) |
| **MAX30102** | `esp32/sante/max30102/online` | Pub (LWT) | Oui | `1` (en ligne) \| `0` (déconnexion brutale) |
| **MAX30102** | `esp32/sante/max30102/doigt` | Pub | Oui | `present` \| `absent` |
| **MAX30102** | `esp32/sante/max30102/etat` | Pub | Oui | `normal` \| `hypoxie` \| `tachycardie` \| `hypertension` |
| **MAX30102** | `esp32/sante/max30102/bpm` | Pub | Oui | Entier (ex. `74`) |
| **MAX30102** | `esp32/sante/max30102/spo2` | Pub | Oui | Entier % (ex. `98`) |
| **MAX30102** | `esp32/sante/max30102/sys_bp` | Pub | Oui | Entier mmHg (ex. `120`), **simulé** |
| **MAX30102** | `esp32/sante/max30102/dia_bp` | Pub | Oui | Entier mmHg (ex. `80`), **simulé** |
| **MAX30102** | `esp32/sante/max30102/confiance` | Pub | Oui | Flottant % (ex. `99.4`) |
| **MAX30102** | `esp32/sante/max30102/json` | Pub | Oui | `{"classe":"normal","bpm":74,"spo2":98,"sys_bp":120,"dia_bp":80,"confiance":99.4}` |
| **MAX30102** | `esp32/sante/max30102/tension` | Sub | Non | Commande : `"150,95"` ou `"reset"` |
| **Caméra S3** | `esp32/sante/medicaments` | Pub *(via `pont_cam.ps1`)* | Non | JSON (`inf_ms`, `fps`, `dist`, `thr`, `total`, `counts`, `dets`) |
| **Caméra S3** | `esp32/sante/camera/image` | Pub *(via `pont_cam.ps1`)* | Non | Image **JPEG binaire** (`240×240`, en-tête `FF D8`) |
| **Alarme** | `esp32/alarme/commande` | Sub | Non | `"ON"` \| `"OFF"` |
| **Alarme** | `esp32/alarme/etat` | Pub | Oui | `"ACTIVE"` \| `"VEILLE"` \| `"ACQUITTEE"` \| `"HORS_LIGNE"` |
| **Alarme** | `esp32/alarme/command` | Pub | Non | `"on"` \| `"off"` (bouton physique) |

> **Notes.**
> - `commande` (avec « e ») va de Node-RED vers la carte d'alarme ; `command` (sans « e ») fait le chemin inverse, depuis le bouton physique.
> - Le libellé `maintenu fermet` est celui du modèle tel qu'il a été entraîné. À harmoniser (en `maintenu ferme`) dans le modèle, le firmware et Node-RED avant la version finale.

### 2.4 Flux de données de bout en bout

Chemin complet d'une donnée, de la mesure physique jusqu'à l'affichage, au journal et à l'alarme.

```mermaid
flowchart LR
    subgraph ACQ["Acquisition et inférence sur ESP32"]
        direction TB
        S1["Capteur MAX30102<br/>BPM, SpO2"] --> I1["Modèle dense int8<br/>classe vitale"]
        S2["Capteur MPU6050<br/>accélération 50 Hz"] --> I2["Modèle de geste<br/>fenêtre 3 s"]
        S3["Caméra OV2640<br/>image 160x160"] --> I3["Modèle FOMO<br/>médicaments"]
    end

    B[("Broker Mosquitto<br/>172.18.32.42:1883")]

    I1 -->|"Wi-Fi, MQTT"| B
    I2 -->|"Wi-Fi, MQTT"| B
    I3 -->|"USB COM6 puis pont_cam.ps1"| B

    B --> NR["Node-RED<br/>machine à états<br/>vérification croisée"]
    NR --> UI["Dashboard 2.0"]
    NR --> CSV["Journal CSV<br/>des prises"]
    NR -->|"esp32/alarme/commande<br/>ON ou OFF"| B
    B --> AL["Carte 4 : alarme<br/>buzzer, LED, bouton"]
    AL -->|"esp32/alarme/etat<br/>et command"| B
```

### 2.5 Arborescence des topics MQTT

```mermaid
flowchart LR
    ROOT["esp32/"]
    ROOT --> SANTE["sante/"]
    ROOT --> ALARME["alarme/"]

    SANTE --> MPU["mpu6050/etat<br/>Pub, retain"]
    SANTE --> MAX["max30102/"]
    SANTE --> MED["medicaments<br/>Pub via pont, JSON"]
    SANTE --> CAM["camera/image<br/>Pub via pont, JPEG"]

    MAX --> M1["online<br/>Pub, LWT"]
    MAX --> M2["doigt<br/>Pub"]
    MAX --> M3["etat<br/>Pub, classe"]
    MAX --> M4["bpm, spo2, confiance<br/>Pub"]
    MAX --> M5["sys_bp, dia_bp<br/>Pub, simulés"]
    MAX --> M6["json<br/>Pub, tout regroupé"]
    MAX --> M7["tension<br/>Sub, commande"]

    ALARME --> A1["commande<br/>Sub : ON ou OFF"]
    ALARME --> A2["etat<br/>Pub : ACTIVE, VEILLE,<br/>ACQUITTEE, HORS_LIGNE"]
    ALARME --> A3["command<br/>Pub : bouton physique"]
```

### 2.6 Vue de déploiement

Qui exécute quoi, et sur quel équipement.

```mermaid
flowchart TB
    subgraph POSTE["Poste patient (démonstration)"]
        direction LR
        BOX["Boîte pilulier unique"]
        C1["Carte 1 : FireBeetle<br/>MPU6050"]
        C2["Carte 2 : FireBeetle<br/>MAX30102"]
        C3["Carte 3 : XIAO ESP32S3 Sense<br/>caméra OV2640"]
        C4["Carte 4 : ESP32 alarme<br/>LED, buzzer, bouton"]
        BOX --- C1
        BOX --- C2
        BOX --- C3
    end

    PC["PC relais (Windows)<br/>pont_cam.ps1, port COM6"]
    WIFI{{"Réseau Wi-Fi du TP"}}

    subgraph RPI["Raspberry Pi 4 : 172.18.32.42"]
        direction LR
        MOSQ["Mosquitto :1883"]
        NODE["Node-RED :1880<br/>Dashboard 2.0"]
        FILES["Fichiers CSV"]
        MOSQ --- NODE
        NODE --- FILES
    end

    AIDANT(["Utilisateur ou aidant<br/>navigateur web"])

    C1 --> WIFI
    C2 --> WIFI
    C4 --> WIFI
    WIFI --> MOSQ
    C3 -->|"USB série"| PC
    PC -->|"Ethernet, MQTT"| MOSQ
    NODE --> AIDANT
```

**À COMPLÉTER** : emplacement réel de chaque capteur sur la boîte (MPU6050 sur le couvercle ou le corps, position de la caméra par rapport au compartiment, position du doigt sur le MAX30102).

### 2.7 Chaîne caméra (USB vers MQTT)

```mermaid
sequenceDiagram
    autonumber
    participant C as Carte 3 (XIAO ESP32S3)
    participant PC as pont_cam.ps1 (COM6)
    participant B as Broker MQTT
    participant NR as Node-RED
    participant UI as Dashboard

    C->>C: Capture image 240x240 et inférence FOMO
    C->>PC: USB série : ligne MED: (JSON de détection)
    C->>PC: USB série : ligne IMG: (JPEG en base64)
    PC->>PC: Décodage base64 vers JPEG binaire
    PC->>B: Publish esp32/sante/medicaments (JSON)
    PC->>B: Publish esp32/sante/camera/image (JPEG)
    B->>NR: mqtt in : détections et image
    NR->>UI: ui-template Caméra Live IA (image, boîtes, compteurs)
```

---

## 3. Matériel et schémas de câblage

### 3.1 Liste du matériel

| Élément | Référence | Rôle | Adresse / liaison |
| :--- | :--- | :--- | :--- |
| Carte 1 | DFRobot FireBeetle ESP32 | Hôte du MPU6050 | Wi-Fi du TP |
| Capteur de geste | Joy-it MPU6050 (accéléromètre + gyroscope) | État de la boîte | I2C `0x68` / `0x69`, 3,3 V |
| Carte 2 | DFRobot FireBeetle ESP32 | Hôte du MAX30102 | Wi-Fi du TP |
| Capteur vital | DFRobot BloodOxygen_S (MAX30102) | BPM et SpO2 | I2C `0x57`, 3,3 V |
| Carte 3 | Seeed XIAO ESP32S3 Sense | Caméra et FOMO | USB série `COM6` |
| Caméra | OV2640 + PSRAM | Images 240×240 | Intégrée à la carte 3 |
| Carte 4 | ESP32 (alarme) | Alarme et acquittement | Wi-Fi du TP |
| Buzzer | Module buzzer passif GT520 | Sirène | Broche `S` sur GPIO 27 |
| LED | LED d'alerte + résistance 220 Ω | Voyant | GPIO 25 |
| Bouton | Bouton poussoir | Acquittement local | GPIO 26 vers GND |
| Serveur | Raspberry Pi 4 | Mosquitto, Node-RED, Dashboard | `172.18.32.42` |
| PC relais | PC Windows | Exécute `pont_cam.ps1` | USB `COM6`, Ethernet |

![Cartes 1 et 2](images/03a_cartes_capteurs.jpg)
![Carte 3 : XIAO ESP32S3 Sense](images/03b_xiao_camera.jpg)
![Carte 4 : alarme](images/03c_carte_alarme.jpg)

### 3.2 Cartes capteurs (I2C)

Sur les cartes **DFRobot FireBeetle ESP32**, les broches I2C portent les sérigraphies **`D/T`** (`GPIO 21`) et **`C/R`** (`GPIO 22`). Chaque capteur dispose de son **propre bus I2C physique** sur sa carte dédiée : ne reliez jamais deux ESP32 ensemble sur SDA/SCL.

```mermaid
flowchart LR
    subgraph C1["Carte 1 : FireBeetle ESP32 (MPU6050)"]
        direction TB
        C1_3V["3V3"]
        C1_GND["GND"]
        C1_SDA["D/T (GPIO 21 - SDA)"]
        C1_SCL["C/R (GPIO 22 - SCL)"]
    end

    subgraph MPU["Module MPU6050 (0x68 / 0x69 - 100 kHz)"]
        direction TB
        M_VCC["VCC (3.3 V)"]
        M_GND["GND"]
        M_SDA["SDA"]
        M_SCL["SCL"]
    end

    C1_3V --- M_VCC
    C1_GND --- M_GND
    C1_SDA --- M_SDA
    C1_SCL --- M_SCL

    subgraph C2["Carte 2 : FireBeetle ESP32 (MAX30102)"]
        direction TB
        C2_3V["3V3"]
        C2_GND["GND"]
        C2_SDA["D/T (GPIO 21 - SDA)"]
        C2_SCL["C/R (GPIO 22 - SCL)"]
    end

    subgraph MAX["DFRobot BloodOxygen_S (0x57)"]
        direction TB
        X_VCC["VCC / VIN (3.3 V)"]
        X_GND["GND"]
        X_SDA["SDA"]
        X_SCL["SCL"]
    end

    C2_3V --- X_VCC
    C2_GND --- X_GND
    C2_SDA --- X_SDA
    C2_SCL --- X_SCL
```

![Schéma de câblage (Cirkit Designer)](images/02_schema_cirkit.png)

### 3.3 Carte d'alarme (carte 4)

Câblage relevé dans le firmware de la carte d'alarme (`LED_PIN 25`, `BUTTON_PIN 26`, `BUZZER_PIN 27`).

```mermaid
flowchart LR
    subgraph ESP["Carte 4 : ESP32 alarme"]
        direction TB
        P25["GPIO 25"]
        P26["GPIO 26 (INPUT_PULLUP)"]
        P27["GPIO 27"]
        GND["GND"]
    end

    R["Résistance 220 ohms"]
    LED["LED d'alerte"]
    BTN["Bouton poussoir"]
    BUZ["Buzzer passif GT520<br/>broche S"]

    P25 --> R --> LED --> GND
    P26 --- BTN --- GND
    P27 -->|"signal"| BUZ
```

| Composant | Broche du composant | Broche de l'ESP32 |
| :--- | :--- | :--- |
| Buzzer passif GT520 | `S` (signal) | `GPIO 27` |
| Buzzer passif GT520 | `VCC` et `GND` | **À COMPLÉTER** (3,3 V ou 5 V selon votre montage, et GND) |
| LED d'alerte | Anode, via résistance 220 Ω | `GPIO 25` |
| LED d'alerte | Cathode | `GND` |
| Bouton (acquittement) | Une patte | `GPIO 26` (`INPUT_PULLUP`, actif au niveau bas) |
| Bouton (acquittement) | L'autre patte | `GND` |

**À COMPLÉTER** : fixation du MPU6050 sur la boîte (couvercle ou corps) et orientation de ses axes.

### 3.4 Identification MQTT et bibliothèques

| Carte | Client ID MQTT unique | Bibliothèques Arduino principales | Liaison réseau |
| :--- | :--- | :--- | :--- |
| **Carte 1 : MPU6050** | `FireBeetle_MPU6050_XXXX` | `PubSubClient`, `Wire`, `mpu6050_inferencing.h` | Wi-Fi du TP |
| **Carte 2 : MAX30102** | `FireBeetle_MAX30102_XXXX` | `PubSubClient`, `Wire`, `DFRobot_BloodOxygen_S`, `MAX30102_inferencing.h` | Wi-Fi du TP |
| **Carte 3 : Caméra S3** | `PC_USB_BRIDGE_MED_CAM` *(via PC)* | `esp_camera`, modèle FOMO Edge Impulse | USB `COM6` → `pont_cam.ps1` → Ethernet |
| **Carte 4 : Alarme** | `ESP32_Pilotage_XXXX` (suffixe issu de l'adresse MAC) | `PubSubClient` | Wi-Fi du TP |

> Ne publiez jamais le mot de passe du Wi-Fi, une clé API ou un identifiant dans ce wiki ni dans les fichiers du dépôt.

---

## 4. Pipeline de données et IA embarquée (Edge Impulse)

Trois modèles tournent sur trois cartes différentes.

| | MAX30102 | MPU6050 | Caméra |
| :--- | :--- | :--- | :--- |
| **Tâche** | Classification de l'état vital | Classification du geste | Détection d'objets |
| **Entrée** | 4 variables : `heart_rate`, `spo2`, `sys_bp`, `dia_bp` | 150 échantillons × 3 axes (3 s à 50 Hz) | Image RGB 160×160 (Squash) |
| **Architecture** | StandardScaler + Dense 32 → 16 → 4 | Classifieur sur fenêtre glissante | FOMO (MobileNetV2 0.35) |
| **Sorties** | `normal`, `hypoxie`, `tachycardie`, `hypertension` | `ouverture`, `fermeture`, `maintenu ouvert`, `maintenu fermet` | `DAFALGAN`, `Doliprane`, `PREDNISOLONE` |
| **Quantification** | int8 | À COMPLÉTER | int8 |
| **Inférence** | environ 1 ms | DSP 0 ms + IA 6 ms, toutes les 500 ms | À COMPLÉTER |
| **Carte** | Carte 2 | Carte 1 | Carte 3 |

### 4.1 Modèle de classification vitale (MAX30102)

Le modèle (`ei-max30102-arduino-1.0.1-impulse-#1`) traite un jeu de données équilibré de **6 000 échantillons** (1 500 par classe), découpé en **4 786 échantillons d'entraînement (80 %)** et **1 214 échantillons de test (20 %)**.

**Origine du jeu de données : À COMPLÉTER** (jeu open source, ou données générées à partir des plages physiologiques ? Précisez comment, avec quel script, et sur quelles plages de valeurs). La section 10 explique pourquoi cette précision est importante.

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

- **Pourquoi `StandardScaler` est indispensable** : sans normalisation, `sys_bp` (105 à 185) domine largement `spo2` (82 à 99). Le modèle ignorait presque `spo2`, et le rappel de la classe `hypoxie` tombait à `35,3 %`.
- **Pourquoi `Dense` et non `1D Conv`** : les 4 valeurs sont des variables tabulaires indépendantes, pas une série temporelle continue. Les couches convolutives (`1D Conv`, `Reshape`, `Flatten`) sont inadaptées à ce type d'entrée.
- **Hyperparamètres retenus** : `100` cycles, *learning rate* `0.005`, *batch size* `32`, *validation set* `20 %`, optimiseur Adam standard.

### 4.2 Modèle de détection du geste (MPU6050)

- **Entrée** : fenêtre glissante de **3 s à 50 Hz** (150 échantillons × 3 axes `accX, accY, accZ` en `m/s²`, calibre `±4g`).
- **Classes** : `ouverture`, `fermeture`, `maintenu ouvert`, `maintenu fermet` (voir la note de la section 2.3).
- **Inférence** locale toutes les `500 ms` sur le **Core 1** de l'ESP32 (`DSP = 0 ms`, `IA = 6 ms`).
- **À COMPLÉTER** : origine et taille du jeu de données (combien d'ouvertures et de fermetures enregistrées, par combien de personnes), précision sur le jeu de test.

![Capture Edge Impulse du modèle MPU6050](images/05_edge_mpu6050.png)

### 4.3 Modèle de détection des médicaments (caméra)

- **Modèle** : **FOMO (`MobileNetV2 0.35`)** quantifié `int8`, détection multi-objets pour `DAFALGAN`, `Doliprane` et `PREDNISOLONE`.
- **Entrée** : **`160×160` RGB (mode `Squash`)**, choisie après l'échec de `YOLO-Pro small (6.9M)` sur la carte (`26 517 ms` d'inférence, `7.1 Mo` de Flash).
- **À COMPLÉTER** : nombre d'images par médicament, conditions d'éclairage et d'arrière-plan, précision et F1 sur le jeu de test, temps d'inférence sur la carte.

![Exemple de détection FOMO](images/06_detection_fomo.png)

---

## 5. Orchestration & Machine à états (Node-RED)

Node-RED centralise la logique métier avec une **machine à états** stockée en contexte (`flow`). Les modèles d'IA perçoivent (état des constantes, de la boîte, du médicament), mais **ce sont des règles fixes dans Node-RED qui décident** quand déclencher ou arrêter l'alarme.

### 5.1 Machine à états

```mermaid
stateDiagram-v2
    [*] --> VEILLE
    VEILLE --> ALARME_PROGRAMMEE : fin du minuteur Node-RED (5 s en démo)
    VEILLE --> ALARME_MEDICALE : MAX30102 anormal (hypoxie, hypertension ou tachycardie)
    ALARME_PROGRAMMEE --> ALARME_MEDICALE : anomalie vitale prioritaire détectée
    ALARME_PROGRAMMEE --> BOITE_OUVERTE : MPU6050 signale une ouverture
    ALARME_MEDICALE --> BOITE_OUVERTE : MPU6050 signale une ouverture
    BOITE_OUVERTE --> VERIFICATION_CAM : la caméra détecte un médicament
    VERIFICATION_CAM --> PRISE_VALIDEE : bon médicament et MPU6050 signale une fermeture
    VERIFICATION_CAM --> BOITE_OUVERTE : mauvais médicament (alerte sonore maintenue)
    ALARME_PROGRAMMEE --> ACQUITTEE : bouton physique ESP32 ou bouton Dashboard
    ALARME_MEDICALE --> ACQUITTEE : bouton physique ESP32 ou bouton Dashboard
    PRISE_VALIDEE --> VEILLE : journalisation CSV et remise à zéro du cooldown
    ACQUITTEE --> VEILLE : cooldown anti-rebond (10 s en démo)
```

| Paramètre | Valeur |
| :--- | :--- |
| Délai du rappel programmé | `5 s` en démonstration, **À COMPLÉTER** pour l'usage réel |
| Cooldown après acquittement | `10 s` en démonstration |
| Délai maximal avant ouverture de la boîte | **À COMPLÉTER** |
| Délai maximal avant prise confirmée par la caméra | **À COMPLÉTER** |

**À COMPLÉTER** : ce qui se passe quand la boîte reste fermée après l'alarme (relance de l'alarme, escalade vers l'aidant), et si cette escalade est déjà implémentée ou fait partie des perspectives.

### 5.2 Logique de décision

Vue algorithmique des règles appliquées à chaque événement reçu par Node-RED.

```mermaid
flowchart TD
    START["Événement reçu<br/>(constantes, geste, caméra, minuteur, bouton)"] --> V{"Anomalie vitale<br/>détectée ?"}
    V -->|"oui"| AM["Alarme médicale<br/>(prioritaire)"]
    V -->|"non"| T{"Minuteur<br/>écoulé ?"}
    T -->|"oui"| AP["Alarme programmée"]
    T -->|"non"| VE["État VEILLE"]

    AM --> ON["Publier ON sur<br/>esp32/alarme/commande"]
    AP --> ON
    ON --> O{"MPU6050 :<br/>boîte ouverte ?"}

    O -->|"oui"| CAM{"Caméra : médicament<br/>conforme à l'attendu ?"}
    CAM -->|"oui"| F{"MPU6050 :<br/>boîte refermée ?"}
    F -->|"oui"| OK["Prise validée<br/>Journal CSV<br/>Publier OFF"]
    F -->|"non"| WAIT["Attendre la fermeture"]
    CAM -->|"non"| KO["Mauvais médicament<br/>Alarme maintenue"]

    O -->|"non"| ACK{"Acquittement<br/>(bouton physique ou Dashboard) ?"}
    ACK -->|"oui"| AQ["État ACQUITTEE<br/>puis VEILLE après 10 s"]
    ACK -->|"non"| TODO["À COMPLÉTER :<br/>relance ou escalade vers l'aidant"]

    OK --> VE
    AQ --> VE
```

| Règle | Comportement |
| :--- | :--- |
| Priorité | Une anomalie vitale est prioritaire sur le rappel programmé |
| Vérification croisée | La prise est validée seulement si le médicament est conforme (caméra) **et** la boîte refermée (MPU6050) |
| Mauvais médicament | L'alerte sonore est maintenue |
| Acquittement | Bouton physique ou bouton du Dashboard, puis délai anti-rebond de 10 s avant retour en veille |
| Journalisation | Chaque prise validée est écrite dans un fichier CSV |
| Tension simulée | Envoyée sur `esp32/sante/max30102/tension` pour tester la classe hypertension |

### 5.3 Carte d'alarme

Comportement du firmware de la carte 4 :

- Sirène **non bloquante** (`millis()`) : alternance **2200 Hz / 1400 Hz** toutes les 250 ms sur le buzzer GT520, avec LED clignotante en phase.
- **Acquittement local** : l'appui sur le bouton coupe l'alarme **même sans Wi-Fi**.
- **Last Will** : la carte publie `HORS_LIGNE` sur `esp32/alarme/etat` si elle perd l'alimentation ou le réseau.
- Retour automatique de `ACQUITTEE` vers `VEILLE` après 8 s d'affichage.
- Les ordres `ON` qui arrivent juste après un acquittement physique (1,5 s) sont ignorés, pour éviter un redéclenchement parasite.

### 5.4 Pages du Dashboard

```mermaid
flowchart LR
    D["Node-RED Dashboard 2.0"] --> P1["Vue d'ensemble<br/>état global, alerte en cours"]
    D --> P2["Biomédical et IA<br/>BPM, SpO2, classe, confiance"]
    D --> P3["Caméra Live IA<br/>ui-template unique :<br/>image, boîtes, compteurs"]
    D --> P4["Pilulier et Alarme<br/>état de la boîte, conformité,<br/>bouton d'acquittement"]
    D --> P5["Historique CSV<br/>journal des prises"]
```

![Dashboard : vue d'ensemble](images/07_dashboard_overview.png)
![Dashboard : caméra live](images/08_dashboard_camera.png)
![Flux Node-RED](images/09_nodered_flow.png)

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
    participant C as Carte 3 (Caméra S3)
    participant PC as pont_cam.ps1 (COM6)

    M->>B: Publish esp32/sante/max30102/etat = hypoxie (SpO2 90%, BPM 82)
    B->>NR: Notification anomalie vitale
    NR->>B: Publish esp32/alarme/commande = ON
    B->>A: Déclenche buzzer et LED
    Note over NR: Dashboard : HYPOXIE<br/>médicament de démo : DAFALGAN
    P->>B: Publish esp32/sante/mpu6050/etat = ouverture
    B->>NR: Ouverture confirmée (chrono démarré)
    C->>PC: USB COM6 : lignes MED (JSON) et IMG (base64)
    PC->>B: Publish esp32/sante/medicaments et camera/image (JPEG binaire)
    B->>NR: Concordance = CONFORME, flux live mis à jour
    P->>B: Publish esp32/sante/mpu6050/etat = fermeture
    B->>NR: Prise validée
    NR->>B: Publish esp32/alarme/commande = OFF
    B->>A: Arrêt de l'alarme
```

---

## 7. Optimisation embarquée & Résultats

### 7.1 Classification biomédicale (MAX30102)

| Configuration testée | Normalisation | Architecture | Cycles / LR / Batch | Accuracy | Loss | Remarque |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **Essai 1 (initial)** | Aucune | `1D Conv` + `Dropout` + `Flatten` | `30` / `0.0005` / `128` | `77,2 %` | `0.50` | `hypoxie` à `35,3 %` de rappel (confondue avec `normal`) |
| **Essai 2 (retenu)** | **`StandardScaler`** | **`Dense 32 → Dense 16`** | **`100` / `0.005` / `32`** | **À COMPLÉTER** | **À COMPLÉTER** | Séparation nette des 4 classes, export `int8` |

**À COMPLÉTER** : matrice de confusion du jeu de test (capture Edge Impulse) et précision / rappel / F1 par classe.

![Matrice de confusion MAX30102](images/04_confusion_max30102.png)

### 7.2 Détection du geste (MPU6050)

| Métrique | Valeur |
| :--- | :--- |
| Précision sur le jeu de test | À COMPLÉTER |
| Temps d'inférence (DSP + IA) | `0 ms + 6 ms` |
| Classes les plus confondues | À COMPLÉTER |

### 7.3 Détection d'objets médicaments (XIAO ESP32S3 Sense)

| Modèle testé | Résolution | Temps d'inférence | RAM / Flash | Remarque |
| :--- | :---: | :---: | :---: | :--- |
| **`YOLO-Pro small (6.9M)`** | `96×96` | `26 517 ms` | `296 Ko` / `7.1 Mo` | `mAP@50 = 0.74`, **`Recall = 0.45`** : non déployable sur ESP32-S3 |
| **`FOMO (MobileNetV2 0.35)`** | **`160×160` (`Squash`)** | **À COMPLÉTER** | **À COMPLÉTER** | Retenu. Précision et F1 : À COMPLÉTER. Un jeu de `400 à 600` images mixtes (plusieurs médicaments par image) est visé pour la version finale. |

---

## 8. Résilience, diagnostic et sécurité

- **Présence temps réel (LWT)** : `esp32/sante/max30102/online` passe automatiquement à `0` si la carte perd brutalement le Wi-Fi ou l'alimentation. La carte d'alarme publie `HORS_LIGNE` de la même manière.
- **Watchdog du capteur I2C (`MAX30102`)** : vérification à chaque cycle (`checkI2CDevice(0x57)`), avec réinitialisation et reconnexion automatique au rebranchement.
- **Barrière anti-zéros et auto-récupération (`MPU6050`)** : rejet des trames `0x00` et `0xFF`, contrôle de la norme gravitationnelle `|a|` (entre `4.0` et `20.0 m/s²`), réinitialisation automatique après 25 lectures invalides consécutives.
- **Anti-rebond du doigt (`MAX30102`)** : la dernière mesure valide est conservée pendant `5 s` (`MAX_CYCLES_SANS_DOIGT = 5`) pour éviter les valeurs `-1` transitoires.
- **Envoi MQTT optimisé (`MPU6050`)** : publication immédiate à chaque changement de classe, puis rappel (*heartbeat*) toutes les `2 s` (`retain = true`), sans transmettre les axes bruts `X`, `Y`, `Z`.
- **Alarme locale** : le bouton physique coupe l'alarme sans dépendre du réseau.
- **Commandes de test sur le port série (115200 bauds)** : `'r'` (reset du capteur MPU6050 ou MAX30102), `'d'` (diagnostic des registres du MPU6050), `'bp 155 95'` et `'bp reset'` (tension simulée), `'test 82 90 120 80'` (validation rapide des 4 classes du MAX30102).

```mermaid
flowchart LR
    subgraph DET["Détection"]
        D1["LWT MQTT<br/>online = 0 / HORS_LIGNE"]
        D2["Watchdog I2C 0x57<br/>à chaque cycle"]
        D3["Filtre de trames MPU6050<br/>0x00, 0xFF, |a| hors 4 à 20"]
    end
    subgraph REA["Réaction"]
        R1["Dashboard : capteur hors ligne"]
        R2["Réinitialisation du capteur"]
        R3["Reset après 25 lectures invalides"]
    end
    subgraph REC["Récupération"]
        C1["Reconnexion automatique<br/>au rebranchement"]
        C2["Dernière valeur valide<br/>conservée 5 s"]
    end
    D1 --> R1
    D2 --> R2 --> C1
    D3 --> R3 --> C1
    R2 --> C2
```

---

## 9. Difficultés rencontrées et solutions

| Problème rencontré | Diagnostic technique | Solution appliquée |
| :--- | :--- | :--- |
| Conflit de compilation (2 modèles Edge Impulse) | Collisions de symboles `run_classifier()` et `EI_CLASSIFIER_*` | Séparation sur **2 cartes FireBeetle ESP32 dédiées** |
| `MAX30102 introuvable sur 0x57` | Inversion `SDA`/`SCL` sur la sérigraphie FireBeetle | Câblage corrigé : **`SDA → D/T (21)`**, **`SCL → C/R (22)`** |
| `PART_ID invalide` / lectures `0xFF` | Bibliothèque SparkFun prévue pour une puce nue, pas pour le module **DFRobot `BloodOxygen_S`** | Remplacement par **`DFRobot_BloodOxygen_S.h`** |
| Accuracy MAX30102 plafonnée à `77,2 %` | Couches `1D Conv` inadaptées et absence de normalisation | **`StandardScaler` + `Dense 32 → 16` + `LR 0.005`** |
| `MPU6050` figé à `(0.00, 0.00, 0.00)` | Conflit `Wire` multi-cœurs et bus `400 kHz` instable sur bus partagé | Exécution **mono-cœur (`Core 1`)**, I2C à **`100 kHz`**, reset `0x6B=0x80`, auto-détection du mode de lecture et barrière sur `\|a\|` |
| `L'accès au port 'COM6' est refusé` | Arduino IDE ou moniteur série gardait le port ouvert | Fermer complètement Arduino IDE avant de lancer `pont_cam.ps1` |
| `XIAO ESP32S3` isolée du PC en Wi-Fi | Sous-réseaux différents et isolation Wi-Fi | Relais **USB série (`COM6`) → MQTT (`pont_cam.ps1`)** vers `172.18.32.42:1883` |
| Modèle `YOLO-Pro` non déployable sur `ESP32S3` | `96×96` trop petit (`Recall = 0.45`), `26 517 ms` d'inférence, `7.1 Mo` de Flash | Retour à **`FOMO (MobileNetV2 0.35)`** en **`160×160`**, mode `Squash`, enrichissement multi-objets |
| Flux vidéo invisible dans Dashboard 2.0 | Widget séparé masqué, hauteur nulle au rendu CSS | Fusion dans **un seul `ui-template`** (`Caméra Live IA`) avec image, `<canvas>` des boîtes et compteurs |

---

## 10. Limites du prototype et perspectives d'évolution

- **Pression artérielle non mesurable par le MAX30102.** Ce capteur optique (PPG) mesure uniquement `BPM` et `SpO2`. Dans ce prototype, `sys_bp` et `dia_bp` sont **simulées** depuis Node-RED pour tester la classe `hypertension`. *Perspective : un tensiomètre oscillométrique Bluetooth, ou un couplage ECG (`AD8232`) et PPG (temps de transit de l'onde de pouls), à valider cliniquement.*
- **Un modèle qui apprend des seuils.** Les classes du modèle vital sont définies par des **seuils**. Le modèle apprend donc ces seuils, et il n'apporte pas plus qu'une règle `if` simple. Son intérêt ici est de démontrer la chaîne TinyML complète (données, entraînement, quantification, déploiement) sur un cas extensible. *Perspective : l'entraîner sur des signaux PPG réels (par exemple pour estimer la fréquence cardiaque ou évaluer la qualité du signal).*
- **Association anomalie → médicament fictive** (voir 1.3). Le médicament réel à prendre dépend de l'ordonnance, pas d'une mesure instantanée. Aucun de ces trois médicaments ne traite les anomalies listées. Dafalgan et Doliprane contiennent tous deux du paracétamol.
- **Seuils non validés médicalement.** Ce sont des valeurs de démonstration, à fixer avec un professionnel de santé.
- **Caméra** : sensible à l'éclairage et aux reflets, entraînée sur **3 médicaments seulement** (un nouveau médicament, ou un changement de marque, demande un nouvel entraînement). Elle est reliée en USB à un PC relais : pour un produit autonome, elle devra se connecter directement au réseau local.
- **Vie privée** : une caméra dans un logement impose un cadrage RGPD (consentement, minimisation, aucun stockage des images). *À COMPLÉTER : ce qui est fait dans le prototype.*
- **Absence de RTC matériel** : le suivi du temps repose sur Node-RED. *Perspective : module `DS3231` ou synchronisation NTP.*
- **Sécurité des communications** : MQTT fonctionne en clair sur le réseau local (port `1883`). *Perspective : TLS (port `8883`), authentification Mosquitto, hébergement conforme (HDS).*
- **Relance et escalade** : le comportement quand la boîte reste fermée après l'alarme n'est pas défini. *Perspective : relances successives puis notification d'un aidant (SMS ou notification).*
- **Pas un dispositif médical.** Un usage réel supposerait un marquage CE et une validation clinique.

```mermaid
flowchart LR
    P["Prototype actuel"] --> N1["Court terme<br/>Harmoniser les libellés<br/>Compléter les métriques<br/>Dataset caméra 400 à 600 images"]
    N1 --> N2["Moyen terme<br/>Caméra directement en Wi-Fi<br/>RTC DS3231 ou NTP<br/>MQTT TLS + authentification"]
    N2 --> N3["Long terme<br/>Tensiomètre BLE ou ECG + PPG<br/>Escalade vers l'aidant<br/>Plan de prise issu de l'ordonnance<br/>Validation clinique, marquage CE"]
```

---

## 11. Équipe & Références

**Formation** : École d'ingénieurs en e-santé, **ISIS Castres (INU Champollion, Groupe INSA)**, promotion FIE4 (2026-2027)

**Équipe** : GHAZOUANI Mohamed Islem · DAHEN Dhouha · SAMB Aminata

**Encadrants** : À COMPLÉTER

**Références**

- HAS, *Hypertension artérielle de l'adulte : dépister tôt, traiter mieux* : https://www.has-sante.fr/jcms/c_2680281/fr/hypertension-arterielle-de-l-adulte-depister-tot-traiter-mieux
- HAS, *Hypertension artérielle : des outils pour une prise en charge optimale* : https://www.has-sante.fr/jcms/pprd_2974311/fr/hypertension-arterielle-des-outils-pour-une-prise-en-charge-optimale
- HAS, *Fiche-repère : risques liés à la prise des médicaments* : https://www.has-sante.fr/upload/docs/application/pdf/2018-03/fiche_repere_prise_de_medicaments_volet_resi_aut_decembre_2016_pdf.pdf
- La Revue du Praticien, *Bon usage des médicaments chez les personnes âgées* : https://www.larevuedupraticien.fr/article/bon-usage-des-medicaments-chez-les-personnes-agees
- ANSM, *Bon usage des médicaments chez les personnes âgées* : https://ansm.sante.fr/dossiers-thematiques/bon-usage-du-medicament/bon-usage-des-medicaments-chez-les-personnes-agees
- DFRobot, *Fermion : MAX30102 PPG Heart Rate and Oximeter Sensor* : https://wiki.dfrobot.com/sen0344/docs/19237
- Edge Impulse, documentation : https://docs.edgeimpulse.com/
- Eclipse Mosquitto : https://mosquitto.org/
- FlowFuse, Node-RED Dashboard 2.0 : https://dashboard.flowfuse.com/

