## 7. Supervision Node-RED et Tableau de Bord

La couche applicative déployée sur le Raspberry Pi (`172.18.32.42:1880`) assure la collecte des messages MQTT, l'analyse des seuils physiologiques et inertiels, le pilotage de l'alarme distante et l'archivage des données. Son développement s'est effectué en deux étapes : une première architecture de validation fonctionnelle, suivie d'une refonte complète orientée exploitation clinique et paramétrage dynamique.

---

### 7.1. Version Initiale : Architecture Simplifiée de Prototypage

La première version du flux reposait sur un routage direct entre les entrées MQTT (`esp32/sante/bpm`, `esp32/sante/spo2`, `esp32/mpu6050/accel`, `esp32/diagnostic/erreur`) et des composants graphiques standards de Node-RED Dashboard 2.0 (`ui-gauge`, `ui-chart` et `ui-table`).

<img width="929" height="582" alt="Flux Node-RED Version Initiale" src="https://github.com/user-attachments/assets/6f1af5a9-eb11-4fef-a8e0-39fde48bf86e" />

Cette première interface permettait de valider la chaîne d'acquisition de bout en bout (affichage des jauges BPM/SpO2, tracé temporel, indicateur de statut matériel et bouton d'acquittement), mais présentait plusieurs limites :
* Seuils d'alerte figés dans le code JavaScript, imposant une modification du flux et un redéploiement à chaque ajustement.
* Absence de temporisation de mise en silence (*snooze*) et gestion binaire de l'alarme.
* Fichier d'archivage CSV unique sans gestion de sessions horodatées ni téléchargement direct depuis l'interface web.

**Aperçu du Dashboard (Version Initiale) :**

<img width="1919" height="882" alt="Dashboard Version Initiale" src="https://github.com/user-attachments/assets/28708ce2-cb0c-452b-b75a-7c018611b9b1" />

---

### 7.2. Version Finale : Architecture Modulaire et Supervision Complète

Le flux Node-RED complet et finalisé est exporté dans le dépôt sous `/node_red/flow_sante.json`. Il est organisé en quatre blocs fonctionnels distincts : ingestion MQTT, moteur d'évaluation et d'enregistrement, composants d'interface utilisateur (`ui-template`) et serveur de téléchargement HTTP.

<img width="1360" height="820" alt="Capture d'écran 2026-11-26 190953" src="https://github.com/user-attachments/assets/864591df-863c-4728-a1fc-660e2af674b2" />

#### Fonctionnalités Implémentées

* **Calcul vectoriel de chute (MPU6050) :** Le nœud `Ingestion capteurs` désérialise l'objet JSON reçu sur `esp32/mpu6050/accel` et calcule la norme euclidienne de l'accélération :
  $$\|\vec{a}\| = \sqrt{a_x^2 + a_y^2 + a_z^2}$$
  Au repos, cette norme avoisine $9,81\,m/s^2$. Un dépassement du seuil haut ($\|\vec{a}\| > 18\,m/s^2$, impact ou choc brusque) ou du seuil bas ($\|\vec{a}\| < 3,5\,m/s^2$, chute libre) déclenche immédiatement l'alerte.
* **Moteur d'alarme et seuils cliniques configurables :** L'alarme (`"ON"` publié sur `esp32/alarme/commande`) se déclenche automatiquement dès que $BPM < 45$ ou $BPM > 120$, que $SpO_2 < 92\,\%$, qu'un code d'erreur matériel non nul est remonté sur `esp32/diagnostic/erreur` ou qu'aucune trame n'est reçue pendant le délai configuré. Un panneau dédié permet de modifier ces seuils à chaud et de les sauvegarder dans `/tmp/sante/seuils.json`.
* **Pilotage multi-actions par bouton physique (ESP32 #3) :** Sur réception des événements du topic `esp32/alarme/etat`, un appui simple coupe l'alarme pendant la durée de silence configurée (*snooze*), tandis qu'un double appui rapide ($< 700\,\text{ms}$) démarre ou arrête une session d'enregistrement CSV.
* **Journalisation horodatée et export HTTP :** Chaque session d'enregistrement génère un fichier distinct dans `/tmp/sante/` (`mesures_AAAA-MM-JJ_HH-MM-SS.csv`, cadencé à une ligne par seconde) téléchargeable directement depuis le navigateur via l'endpoint `GET /sante/export`.

**Aperçu du Dashboard (Version Finale — Vue d'ensemble et Courbes en direct) :**

<img width="1913" height="848" alt="Capture d'écran 2026-11-26 190621" src="https://github.com/user-attachments/assets/82422248-e858-4aa5-80f2-c5a3028e2600" />

**Aperçu du Dashboard (Version Finale — Seuils d'alarme et Commandes d'enregistrement) :**

<img width="1913" height="856" alt="Capture d'écran 2026-11-26 190702" src="https://github.com/user-attachments/assets/7b2f1763-7b76-4be1-ba04-4d645c5fa2ed" />