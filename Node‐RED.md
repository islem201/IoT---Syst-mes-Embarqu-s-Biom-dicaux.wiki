7.Supervision Node-RED et Tableau de Bord


Le flux Node-RED complet est exporté dans /node_red/flow_sante.json
<img width="1360" height="820" alt="Capture d&#39;écran 2026-11-26 190953" src="https://github.com/user-attachments/assets/864591df-863c-4728-a1fc-660e2af674b2" />

Fonctionnalités implémentées dans Node-RED :
-Calcul vectoriel de chute (MPU6050) : Un nœud function parse le JSON reçu sur esp32/mpu6050/accel et calcule la norme euclidienne un pic(impact) ou (chute libre) déclenche l'alerte.
-Seuils cliniques automatisés : L'alarme se déclenche automatiquement si BPM < 45 ou > 120, si SpO_2 < 92, ou si un code erreur matériel $est remonté.
-Journalisation et export CSV : Chaque mesure est horodatée, affichée dans un tableau dynamique (ui-table) et enregistrée automatiquement dans le fichier mesures_sante.csv sur le Raspberry Pi.

Version Initial : 
<img width="1919" height="882" alt="image" src="https://github.com/user-attachments/assets/28708ce2-cb0c-452b-b75a-7c018611b9b1" />

Version Final:




<img width="1913" height="848" alt="Capture d&#39;écran 2026-11-26 190621" src="https://github.com/user-attachments/assets/82422248-e858-4aa5-80f2-c5a3028e2600" />

<img width="1913" height="856" alt="Capture d&#39;écran 2026-11-26 190702" src="https://github.com/user-attachments/assets/7b2f1763-7b76-4be1-ba04-4d645c5fa2ed" />

