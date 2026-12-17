# Inhalateur Connecté – Suivi de l'Asthme (IoT & TinyML)

## Présentation du projet
Ce projet s'inscrit dans la thématique IoT - Systèmes Embarqués Biomédicaux. Il vise à concevoir un prototype d'inhalateur connecté destiné aux patients asthmatiques afin de vérifier la bonne exécution de la prise de traitement, de suivre l'impact physiologique immédiat (pouls et saturation en oxygène) et de centraliser les données en temps réel.

_Documentation rédigée par ARRAS AMIR-MEHDI BESSIBES- BADR EDDINE JAID._

## Fonctionnalités principales
Détection de la prise : mesure de l'appui mécanique sur la cartouche pour confirmer le déclenchement et suivre les doses.
Validation de l'inhalation par IA : analyse audio en temps réel via un modèle entraîné sur Edge Impulse pour vérifier que le patient inspire correctement au moment de la prise (et détecter un déclenchement à vide ou une toux).

Suivi physiologique : mesure de la fréquence cardiaque (BPM) et de la saturation en oxygène (SpO₂) afin de repérer une crise ou un effet secondaire du traitement (tachycardie).
Retour utilisateur immédiat : alertes sonores locales via un buzzer en cas de mauvaise prise ou d'anomalie.
Supervision à distance : transmission des données en Wi-Fi / MQTT vers un tableau de bord Node-RED (et possibilité de renvoyer des commandes d'alerte vers l'inhalateur).

## Architecture matérielle
Le système est réparti sur deux microcontrôleurs ESP32 (WROOM-32) communiquant en MQTT avec un serveur Raspberry Pi hébergeant Node-RED :

### ESP32 n°1 – Capteurs physiologiques, pression & alertes

| Composant | Modèle | Branchement / Interface | Rôle |
| :--- | :--- | :--- | :--- |
| **Capteur de force** | DFRobot Gravity Thin Film Pressure Sensor V1 | `IO36` (Analogique) | Détection de l'appui sur l'inhalateur |
| **Capteur cardiaque & oxymètre** | DFRobot Heart Rate & Oximeter V1.0.0 | `IO25` (SDA) / `IO26` (SCL) – I2C | Mesure du BPM, de la SpO₂ et de la température |
| **Buzzer** | eKeyes | `IO18` | Retour sonore local et alertes pilotées depuis Node-RED |

### ESP32 n°2 – Acquisition audio & IA embarquée

| Composant | Modèle | Branchement / Interface | Rôle |
| :--- | :--- | :--- | :--- |
| **Microphone AGC** | MAX9814 | `IO34` (Analogique – ADC1) | Capture du souffle / de la respiration pour l'inférence du modèle IA |

## Technologies utilisées
* **Embarqué :** ESP32 (C++ / Arduino IDE)
* **Intelligence Artificielle (TinyML) :** Edge Impulse (classification audio)
* **Réseau & IoT :** Wi-Fi, protocole MQTT (broker Mosquitto sur Raspberry Pi)
* **Visualisation & Orchestration :** Node-RED

<img width="1752" height="2336" alt="Gemini_Generated_Image_4ffbcfd00440d790" src="https://github.com/user-attachments/assets/0cc4e1df-0a1f-48df-929f-bb844f53d28f" />

<img width="1904" height="897" alt="Screenshot 2026-12-17 084414" src="https://github.com/user-attachments/assets/534574e5-0e55-4e98-b011-a89d8f261c44" />
<img width="1524" height="871" alt="Screenshot 2026-12-17 173752" src="https://github.com/user-attachments/assets/f7d15445-354a-455e-963b-bed70ea2f545" />
<img width="1555" height="889" alt="Screenshot 2026-12-17 173739" src="https://github.com/user-attachments/assets/38c06588-8fb2-4fbe-83a8-a5f4698ae6de" />
<img width="1540" height="883" alt="Screenshot 2026-12-17 173703" src="https://github.com/user-attachments/assets/91fa8665-3113-42d0-a5c3-67249807fb6a" />
<img width="745" height="467" alt="Screenshot 2026-12-17 123726" src="https://github.com/user-attachments/assets/cba80e90-72d4-408d-9326-75b6a00c74e9" />
<img width="1484" height="620" alt="Screenshot 2026-12-17 122213" src="https://github.com/user-attachments/assets/9a1761b6-9fc9-4b58-8615-e3caaed351a8" />
<img width="713" height="477" alt="Screenshot 2026-12-17 122202" src="https://github.com/user-attachments/assets/98032a3d-8043-4d1d-94bc-8d389d567441" />
<img width="1515" height="796" alt="Screenshot 2026-12-17 120524" src="https://github.com/user-attachments/assets/b3c35dad-bfc8-4bee-b95d-363caa96dc5a" />

