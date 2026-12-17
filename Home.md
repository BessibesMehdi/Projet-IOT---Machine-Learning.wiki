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

<img width="1752" height="2336" alt="Gemini_Generated_Image_4ffbcfd00440d790" src="https://github.com/user-attachments/assets/8f96024c-37a0-44fd-a582-b05da004b447" />
