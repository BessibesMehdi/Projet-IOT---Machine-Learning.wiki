# Inhalateur Connecté – Suivi de l'Asthme (IoT & TinyML)

## Présentation du projet
Ce projet s'inscrit dans la thématique **IoT – Systèmes Embarqués Biomédicaux**. Il vise à concevoir un prototype d'inhalateur connecté destiné aux patients asthmatiques afin de vérifier la bonne exécution de la prise de traitement, d'évaluer le risque physiologique en temps réel (pouls et saturation en oxygène) et de centraliser le suivi à distance.

_Documentation rédigée par ARRAS AMIR – MEHDI BESSIBES – BADR EDDINE JAID._

## Fonctionnalités principales
* **Détection de la prise :** mesure de l'appui mécanique sur la cartouche pour confirmer le déclenchement (avec hystérésis) et compter les doses.
* **Validation de la respiration par IA audio :** écoute et classification continue via un modèle **Edge Impulse** (`inspiration`, `expiration`, `pschitt`, `toux`, `bruit_ambiant`, `unknown` + score d'anomalie) pour vérifier la coordination appui/inspiration et repérer une expiration parasite ou une toux.
* **Suivi physiologique & détection de risque par IA :** mesure de la fréquence cardiaque (BPM) et de la saturation en oxygène (SpO₂), analysées par un second modèle **Edge Impulse** (`High_Risque` / `Low_Risque`) doublé d'un seuil de sécurité sur la SpO₂ (`< 92 %`).
* **Retour utilisateur immédiat :** indicateurs visuels par 3 LEDs (verte : bonne prise ; rouge : prise en cours / mauvais geste ; jaune : risque ou toux répétée) et retours sonores locaux via le buzzer.
* **Supervision et orchestration à distance :** transmission en Wi-Fi / MQTT vers un tableau de bord **Node-RED** (affichage temps réel, conseils texte, présence `en ligne` / `hors ligne`, alarme toux répétée et bouton d'acquittement du buzzer).

## Architecture matérielle
Le système est réparti sur deux microcontrôleurs **ESP32 (WROOM-32)** communiquant en **MQTT** via un Raspberry Pi hébergeant Mosquitto et Node-RED :

### ESP32 n°1 – Capteurs, alertes & IA physiologique

| Composant | Modèle | Branchement / Interface | Rôle |
| :--- | :--- | :--- | :--- |
| **Capteur de force** | DFRobot Gravity Thin Film Pressure Sensor V1 | `IO36` (Analogique) | Détection de l'appui sur l'inhalateur et comptage des doses |
| **Capteur cardiaque & oxymètre** | DFRobot Heart Rate & Oximeter V1.0.0 | `IO25` (SDA) / `IO26` (SCL) – I2C | Mesure du BPM et de la SpO₂ (entrées du modèle de risque) |
| **Buzzer** | eKeyes | `IO18` | Bip de validation et alarme sonore en cas de risque |
| **LED verte** | LED + résistance | `IO5` | Validation d'une bonne prise (5 s) |
| **LED rouge** | LED + résistance | `IO13` | Fixe : prise en cours / Clignotante : mauvais geste |
| **LED jaune** | LED + résistance | `IO27` | Clignotante : alerte risque ou toux répétée |

### ESP32 n°2 – Acquisition audio & IA embarquée

| Composant | Modèle | Branchement / Interface | Rôle |
| :--- | :--- | :--- | :--- |
| **Microphone AGC** | MAX9814 | `IO34` (Analogique – ADC1) | Capture continue du souffle et des sons pour l'inférence audio |

## Technologies utilisées
* **Embarqué :** ESP32 (C++ / Arduino IDE)
* **Intelligence Artificielle (TinyML) :** Edge Impulse (classification audio + détection d'anomalie K-means sur l'ESP32 n°2 ; classification du risque BPM/SpO₂ sur l'ESP32 n°1)
* **Réseau & IoT :** Wi-Fi, protocole MQTT (broker Mosquitto sur Raspberry Pi 4)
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

