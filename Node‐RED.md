7.Supervision Node-RED et Tableau de Bord

Le flux Node-RED complet est exporté dans /node_red/flow_sante.json
<img width="1128" height="744" alt="image" src="https://github.com/user-attachments/assets/3a82a8a7-9278-4302-adbc-b4326bdad523" />


Fonctionnalités implémentées dans Node-RED :
-Calcul vectoriel de chute (MPU6050) : Un nœud function parse le JSON reçu sur esp32/mpu6050/accel et calcule la norme euclidienne un pic(impact) ou (chute libre) déclenche l'alerte.
-Seuils cliniques automatisés : L'alarme se déclenche automatiquement si BPM < 45 ou > 120, si SpO_2 < 92, ou si un code erreur matériel $est remonté.
-Journalisation et export CSV : Chaque mesure est horodatée, affichée dans un tableau dynamique (ui-table) et enregistrée automatiquement dans le fichier mesures_sante.csv sur le Raspberry Pi.

<img width="1919" height="613" alt="image" src="https://github.com/user-attachments/assets/8d8e75e3-3ec2-4229-9f05-d11a1a8d9acd" />
<img width="1907" height="497" alt="image" src="https://github.com/user-attachments/assets/a2bc5665-34e4-4d5d-8fe8-f19cfd67343a" />

