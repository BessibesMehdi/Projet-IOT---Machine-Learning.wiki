# Inhalateur connecté : suivi de l'asthme (IoT et TinyML)

 <img width="300" height="300" alt="image" class="center" src="https://github.com/user-attachments/assets/71455fbc-c7f5-4187-99ae-4c861791239b" /> 


_Documentation rédigée par ARRAS AMIR, MEHDI BESSIBES et BADR EDDINE JAID._

lien nodered: http://172.18.32.40:1880/dashboard/patient

## Sommaire
1. [Introduction et objectif du projet](#1-introduction-et-objectif-du-projet)
2. [Architecture réseau et communication MQTT](#2-architecture-réseau-et-communication-mqtt)
3. [Matériel et fonctionnement du système](#3-matériel-et-fonctionnement-du-système)
   - [Démonstration de l'algorithme](#démonstration-de-lalgorithme)
4. [Fonctionnement et tableau de bord Node-RED](#4-fonctionnement-et-tableau-de-bord-node-red)
5. [Comparaison des modèles et résultats Edge Impulse](#5-comparaison-des-modèles-et-résultats-edge-impulse)
6. [Tests en temps réel](#6-tests-en-temps-réel)
7. [Limites et pistes d'amélioration](#7-limites-et-pistes-damélioration)

---

## 1. Introduction et objectif du projet

Ce projet s'inscrit dans la thématique Pharmacologie, autour du bon usage du médicament, avec pour objectif d'aider une personne asthmatique à mieux utiliser son inhalateur au quotidien.

L'inhalateur n'est efficace que si le geste est bien coordonné : il faut appuyer sur la cartouche tout en inspirant au bon moment afin que le produit atteigne correctement les poumons. Suivre en parallèle le pouls et la saturation en oxygène permet aussi de repérer plus rapidement une crise naissante ou un effet secondaire du traitement, comme une accélération inhabituelle du rythme cardiaque.

Pour répondre à ce besoin, nous avons conçu un prototype reposant sur deux cartes ESP32 et sur deux petits modèles d'intelligence artificielle embarquée (TinyML via Edge Impulse). Le système cherche à répondre simultanément à trois questions simples : vérifier si la personne a appuyé assez fort grâce au capteur de force, contrôler qu'elle a inspiré au bon moment grâce au microphone et au modèle audio, et évaluer si son état physiologique est normal grâce à l'oxymètre, au modèle de risque et à un seuil fixe de sécurité sur la SpO₂.

Le modèle audio reconnaît cinq classes principales (l'inspiration, l'expiration, le pschitt, la toux et le bruit ambiant), auxquelles s'ajoutent une classe dédiée aux sons inconnus et un score d'anomalie. Sur le dispositif lui-même, l'utilisateur reçoit un retour immédiat par trois LED et un buzzer, tandis que toutes les données remontent en direct vers un tableau de bord Node-RED chargé de conserver l'historique, de tracer des statistiques et de gérer les alarmes.

Les deux cartes sont programmées en C++ depuis Arduino IDE. Les modèles projet_iot_micro_inferencing.h pour la partie audio et projet_2_iot_inferencing.h pour le pouls et la SpO₂ ont été entraînés sur Edge Impulse, puis exportés avec le compilateur EON afin de tenir dans la mémoire limitée des microcontrôleurs. Tous les calculs d'intelligence artificielle sont donc exécutés directement sur les ESP32, sans passer par un ordinateur.

Les échanges transitent ensuite en Wi-Fi local via le protocole MQTT, grâce au broker Mosquitto et à Node-RED hébergés sur un Raspberry Pi 4 à l'adresse 172.18.32.40 (port 1883).

Ce prototype reste un projet pédagogique et ne constitue en aucun cas un dispositif médical.

---

## 2. Architecture réseau et communication MQTT

<img width="450" alt="Gemini_Generated_Image_4ffbcfd00440d790" src="https://github.com/user-attachments/assets/7184d062-0ea4-4e7c-992b-5a486ff01924" />

Notre prototype repose sur deux microcontrôleurs indépendants qui communiquent uniquement par le réseau, sans aucun câble entre eux, ce qui simplifie le montage et permet de mieux répartir les calculs.

La première carte, dédiée aux capteurs (sketch_esp2_freq_card.ino, identifiée comme inhalateur-capteurs), prend en charge le capteur de force, l'oxymètre, le modèle de détection de risque, les trois LED ainsi que le buzzer. La seconde carte, dédiée à l'audio (sketch_iot_esp1_micro.ino, identifiée par inhalateur-audio suivi de son adresse MAC), ne gère que le microphone : elle enregistre et classe les sons en boucle à 8 000 Hz sans risquer de ralentir la lecture des autres capteurs.

Au centre de cette architecture, le Raspberry Pi 4 fait tourner le broker Mosquitto et Node-RED. Pour réagir vite au moment de la prise, l'ESP32 capteurs s'abonne directement au topic inhalateur/audio afin de croiser l'appui et la respiration, pendant que Node-RED sauvegarde l'historique sur le disque, repère les épisodes de toux répétées et gère l'arrêt des alarmes.

```mermaid
flowchart LR
MIC["Micro MAX9814"] --> E2["ESP32 audio<br/>modele audio"]
FOR["Capteur de force"] --> E1["ESP32 capteurs<br/>modele de risque"]
OXY["Oxymetre"] --> E1
E2 -->|"inhalateur/audio"| MQ["Mosquitto<br/>Raspberry Pi 4"]
E1 -->|"inhalateur/capteurs<br/>inhalateur/conseil"| MQ
MQ -->|"inhalateur/audio<br/>inhalateur/alarme<br/>inhalateur/acquittement"| E1
MQ <--> NR["Node-RED<br/>onglet TinyML"]
NR --> DB["Tableau de bord"]
E1 --> OUT["LED et buzzer"]
```

Pour éviter les coupures et les pertes de paquets pendant les essais, nous avons ajouté plusieurs réglages sur les deux cartes. La mémoire réservée aux messages MQTT a été agrandie à 768 octets sur chaque ESP32 (via mqtt.setBufferSize), car le message audio contient l'ensemble des probabilités et dépasse la limite de 256 octets prévue par défaut.

Chaque carte utilise également le mécanisme Last Will afin de publier automatiquement « en ligne » à sa connexion et de passer sur « hors ligne » en cas de coupure imprévue. Enfin, nous avons désactivé la mise en veille du Wi-Fi sur l'ESP32 audio (WiFi.setSleep à false), dérivé son identifiant client de son adresse MAC pour éviter tout conflit sur le broker, et limité le délai d'attente réseau à 2 secondes côté capteurs afin que le programme reste fluide même si le broker ne répond plus.

### Cartographie des topics MQTT

| Topic | Émetteur → Récepteur | Contenu |
| :--- | :--- | :--- |
| inhalateur/audio | ESP32 audio → ESP32 capteurs et Node-RED | JSON : classe, score, micro, anomalie, probas, dsp, classification |
| inhalateur/audio/etat | ESP32 audio (Last Will) → broker | « en ligne » / « hors ligne » (retained) |
| inhalateur/capteurs | ESP32 capteurs → Node-RED, chaque seconde | JSON : force, doses, bpm, spo2, classe, confiance, risque |
| inhalateur/capteurs/etat | ESP32 capteurs (Last Will) → broker | « en ligne » / « hors ligne » (retained) |
| inhalateur/conseil | ESP32 capteurs → broker | Messages : « Bonne prise », « Dose perdue... », « Risque detecte... » |
| inhalateur/alarme | Node-RED → ESP32 capteurs | ON (toux répétée) / OFF (retained) |
| inhalateur/acquittement | Bouton du tableau de bord → ESP32 capteurs et Node-RED | Coupe le buzzer et arrête l'alarme de toux |

---

## 3. Matériel et fonctionnement du système

### Photos des montages réels

#### Montage ESP32 n°1 : capteurs physiologiques, force, LED et buzzer

<img width="420" alt="IMG_7878" src="https://github.com/user-attachments/assets/c09a41dc-4fe1-449d-bfc7-de62df409355" />

Sur cette grande plaque d'essai, la carte FireBeetle ESP32 est reliée à l'ensemble des composants de mesure et d'alerte. L'oxymètre DFRobot muni de sa sangle velcro se trouve en haut, le capteur de force Gravity est placé en bas à gauche, tandis que les trois LED (jaune, rouge et verte) protégées par leurs résistances et le buzzer eKeyes en bas assurent le retour visuel et sonore immédiat.

#### Montage ESP32 n°2 : microphone MAX9814

<img width="520" alt="IMG_7879" src="https://github.com/user-attachments/assets/b85ce46b-8ce0-4769-8c3c-f2feddd83d73" />

Cette deuxième carte FireBeetle ESP32, installée sur une plaque plus compacte, est entièrement réservée au microphone MAX9814. Isoler l'acquisition audio de cette façon évite que l'enregistrement continu et les calculs d'IA sonore ne viennent perturber la lecture de l'oxymètre ou du capteur de force.

### Récapitulatif du câblage

#### ESP32 n°1 : capteurs, alertes et IA physiologique (sketch_esp2_freq_card.ino)

| Composant | Modèle | Broche / Bus | Rôle |
| :--- | :--- | :--- | :--- |
| Capteur de force | DFRobot Gravity Thin Film Pressure Sensor V1 | IO36 (ADC1) | Détecte l'appui et compte les doses |
| Oxymètre et pouls | DFRobot Heart Rate & Oximeter V1.0.0 | IO25 (SDA) / IO26 (SCL), I2C 0x57 | Mesure le pouls et la SpO₂ toutes les 4 s |
| Buzzer | eKeyes | IO18 | Bip de validation (1500 Hz), alarme de risque (2600 Hz) |
| LED verte | LED + résistance | IO5 | Bonne prise (fixe 5 s) |
| LED rouge | LED + résistance | IO13 | Fixe : prise en cours. Clignotante : mauvais geste (3 s) |
| LED jaune | LED + résistance | IO27 | Clignotante (300 ms) : risque ou toux répétée |

#### ESP32 n°2 : acquisition audio et IA embarquée (sketch_iot_esp1_micro.ino)

| Composant | Modèle | Broche / Bus | Rôle |
| :--- | :--- | :--- | :--- |
| Microphone AGC | MAX9814 | IO34 (ADC1) | Enregistre le son à 8 000 Hz (gain logiciel de 16) |

Les deux capteurs analogiques ont volontairement été branchés sur des broches ADC1, car le second convertisseur analogique (ADC2) de l'ESP32 devient inutilisable dès que le Wi-Fi est activé.

### Comment le système réagit

Pendant la prise, l'ESP32 capteurs reconnaît un appui dès que la force mesurée dépasse 2000, puis attend que la pression redescende sous 1500 avant d'autoriser une nouvelle détection, ce qui empêche de compter deux fois le même geste. Dès l'appui, la LED rouge reste allumée en fixe pendant 5 secondes au maximum, le temps d'attendre le souffle du patient.

Si une inspiration a déjà été entendue dans les 2 secondes qui précèdent l'appui, ou si elle arrive dans les 5 secondes qui suivent, la LED verte s'allume pendant 5 secondes, le buzzer émet un court bip de 150 ms et le message « Bonne prise » est envoyé. En revanche, si une expiration est captée après l'appui (« N'expirez pas : inspirez en appuyant ») ou si aucune inspiration n'arrive au bout des 5 secondes (« Dose perdue : recommencez en inspirant »), la LED rouge se met à clignoter pendant 3 secondes pour signaler que le geste est à recommencer.

En parallèle de ce geste, l'oxymètre suit régulièrement l'état de la personne. Lorsqu'aucun doigt n'est posé sur le capteur, l'état reste sur EN_ATTENTE et aucune prédiction n'est lancée. Dès qu'une mesure valide est disponible, le modèle classe toutes les 4 secondes le couple pouls et SpO₂ en High_Risque ou Low_Risque.

Une mesure est jugée préoccupante lorsque le modèle prédit High_Risque avec au moins 60 % de confiance, ou lorsque la SpO₂ passe sous 92 % grâce à notre seuil fixe de sécurité. À l'inverse, une mesure est considérée comme normale quand le modèle ne détecte pas de risque et que la SpO₂ atteint au moins 94 %. Pour qu'un simple mouvement du doigt ne provoque pas de fausse alerte, le programme attend deux mesures identiques d'affilée avant de changer d'état.

Lorsque le risque est confirmé, la LED jaune clignote et le buzzer sonne chaque seconde (2600 Hz pendant 400 ms), puis s'arrête dès que l'état redevient normal ou que l'utilisateur l'acquitte depuis Node-RED. Cette même LED jaune clignote aussi lorsque Node-RED signale des toux répétées.

### Démonstration de l'algorithme

L'intérêt principal du prototype est de croiser trois informations qui ne suffisent pas prises séparément : la force d'appui, le souffle et l'état physiologique de la personne.

```mermaid
flowchart TD
A["Appui detecte"] --> B{"Force > 2000 ?"}
B -->|"oui"| C["Appui assez fort"]
B -->|"non, entre 600 et 2000"| D["Appui trop leger"]
C --> E{"Souffle entendu<br/>en moins de 5 s ?"}
D --> E
E -->|"inspiration"| F{"Appui assez fort ?"}
E -->|"expiration, toux, rien,<br/>ou inspiration tardive"| H["Prise a corriger<br/>+ conseil adapte"]
F -->|"oui"| G["Prise reussie"]
F -->|"non"| H
G --> I["Historique et camemberts"]
H --> I
```

La règle de validation est simple : une prise est réussie uniquement lorsque l'appui est assez fort et que l'inspiration intervient au bon moment. L'état de la personne (pouls et SpO₂) est bien ajouté au rapport, mais il ne bloque pas la validation du geste. Une personne peut tout à fait effectuer un bon geste tout en étant en situation de risque : dans ce cas, le système valide la prise tout en affichant l'état de risque et en déclenchant son alerte séparément.

Ce traitement est réalisé dans Node-RED par la fonction Calculer la prise. Dès que la force dépasse 600 ou que l'ESP32 enregistre une nouvelle dose, une prise est ouverte afin de repérer aussi les appuis trop légers. L'algorithme vérifie d'abord si une inspiration a déjà été détectée dans les 2 secondes précédentes, car il est fréquent de commencer à inspirer juste avant d'enfoncer la cartouche. Pendant la fenêtre de mesure, il conserve la force maximale atteinte pour savoir si la cartouche a vraiment été pressée, et retient le premier souffle utile entendu afin de produire un seul verdict par prise.

Pour éviter les confusions de chronologie, les expirations et les toux reçues pendant la première seconde et demie sont ignorées, car le son analysé correspond encore à ce qui s'est passé avant l'appui. De même, une inspiration qui arrive plus de 3 secondes après l'appui est jugée tardive. Dès que la force et le souffle sont connus, ou au bout de 5 secondes au maximum, la fonction conclut, compose un conseil adapté et l'enregistre dans l'historique.

#### Tous les cas possibles

| Appui | Souffle | Résultat | Conseil affiché |
| :--- | :--- | :---: | :--- |
| Fort | Inspiration | Réussie | C'est bon, prise réussie |
| Fort, après une erreur | Inspiration | Réussie | C'est bon, vous avez corrigé votre geste |
| Fort | Expiration | À corriger | Inspirez au lieu d'expirer |
| Fort | Toux | À corriger | Calmez la toux avant de recommencer |
| Fort | Inspiration tardive | À corriger | Inspirez dès l'appui |
| Fort | Rien | À corriger | Inspirez en appuyant |
| Léger | Inspiration | À corriger | Appuyez plus fort |
| Léger | Expiration | À corriger | Appuyez plus fort et inspirez au lieu d'expirer |

#### Exemple suivi du début à la fin

_Cet exemple illustre le déroulement du calcul avec des valeurs fictives, et ne correspond pas à un relevé réel._

| Temps | Événement | Ce que retient l'algorithme |
| :---: | :--- | :--- |
| 0,0 s | La force monte à 1200 | Prise ouverte, appui léger |
| 1,8 s | Le micro reconnaît « expiration » | Souffle retenu : expiration |
| 2,5 s | Le doigt se retire | Force maximale de 1200, donc trop léger |
| 2,5 s | Conclusion | À corriger : « Appuyez plus fort et inspirez au lieu d'expirer » |
| 10,0 s | Nouvel appui, la force monte à 2600 | Nouvelle prise, appui fort |
| 11,2 s | Le micro reconnaît « inspiration » | Souffle retenu : inspiration |
| 12,0 s | Conclusion | Réussie : « C'est bon, vous avez corrigé votre geste » |

Enfin, pour l'alarme de toux, Node-RED déclenche une alerte uniquement si au moins 2 des 3 derniers sons sont reconnus comme de la toux avec une confiance supérieure ou égale à 80 %. Une toux isolée restant banale, ce filtrage empêche qu'une simple erreur ponctuelle du modèle audio ne lance l'alarme.

---

## 4. Fonctionnement et tableau de bord Node-RED

### Vue développeur du flux Node-RED

<img width="680" alt="xxxxxx" src="https://github.com/user-attachments/assets/37eaf97f-56a2-458c-bef8-a58b0e6a7cfb" />

Le flux Node-RED se lit de gauche à droite et s'organise autour de cinq grandes étapes. À l'entrée, les deux blocs MQTT Micro et Capteurs reçoivent les messages des ESP32, qui passent ensuite par la fonction Filtrer afin d'écarter les messages illisibles et de limiter le débit, avant d'être orientés par le bloc Quel ESP32 ? vers la bonne branche.

En parallèle, les blocs Micro en ligne ? et Capteurs en ligne ? surveillent l'activité des deux cartes : si aucune nouvelle donnée n'arrive pendant 10 secondes, le voyant correspondant bascule automatiquement sur « hors ligne » sur le tableau de bord.

Vient ensuite la partie traitement. Côté audio, la fonction Derniers sons alimente la carte Son détecté, le tableau des sons et le graphique associé. Côté capteurs, Lire les capteurs met à jour l'état de la personne et repère les nouveaux appuis. La fonction Calculer la prise croise alors la force et le souffle selon l'algorithme détaillé plus haut, puis transmet son verdict à Rapport des prises pour actualiser la dernière prise, l'historique et les compteurs. De son côté, Dessiner les camemberts prépare les trois diagrammes circulaires (bilan des prises, erreurs fréquentes et derniers sons), tandis que le bloc Alarme surveille les toux répétées, met à jour le bandeau d'alerte et pilote la LED jaune de l'ESP32 capteurs.

Pour ne rien perdre entre deux lancements, chaque prise validée ou à corriger est écrite dans un fichier par le bloc Enregistrer. Au démarrage de Node-RED, Relire l'historique recharge automatiquement les anciennes données, tandis que le bouton Effacer l'historique vide l'affichage et supprime ce fichier. Enfin, le bouton Arrêter les alarmes publie sur inhalateur/acquittement afin que l'ESP32 coupe son buzzer et que Node-RED éteigne l'alarme de toux, pendant que le bloc Style (couleurs) se charge uniquement de la mise en forme visuelle.

### Interface utilisateur (Dashboard)

Le tableau de bord a été conçu pour se lire en deux temps : d'abord une vue centrée sur l'instant présent afin de guider la personne pendant sa prise, puis une vue bilan dédiée au suivi des tendances et de l'historique.

#### Vue temps réel et gestion des alarmes

<img width="750" alt="unknown" src="https://github.com/user-attachments/assets/d94c1ffb-c61d-4608-901d-f53df50f6914" />

#### Vue bilan statistique et historique

<img width="750" alt="ddddd" src="https://github.com/user-attachments/assets/3c6ac502-0ce8-4fc4-81cd-e5a1e915f9b6" />

---

## 5. Comparaison des modèles et résultats Edge Impulse

### Origine des données

Pour entraîner le modèle audio, nous nous appuyons sur des sons d'inspiration, d'expiration et de pschitt issus du jeu de données RDA / pMDI Inhaler Use Audio Dataset (S. Nousias et al., IEEE Access, 2018, licence CC BY-NC-ND 4.0, https://www.kaggle.com/datasets/stanou/pmdi-inhaler-use-audio-dataset)], complétés par des extraits de toux et de bruits du quotidien provenant de ESC-50 (K. J. Piczak, 2015, licence CC BY-NC 3.0, https://github.com/karolpiczak/ESC-50).

Pour le modèle de risque basé sur le pouls et la SpO₂, les données proviennent de Kaggle (https://www.kaggle.com/datasets/nasirayub2/human-vital-sign-dataset) . La répartition retenue entre les données d'entraînement et les données de test est de  80 % / 20 %.

### A. Modèle audio : ESP32 n°2 (projet_iot_micro_inferencing.h)

Pour permettre à l'ESP32 de reconnaître les sons liés à l'inhalateur, nous avons découpé le signal enregistré à 8 000 Hz en fenêtres d'une seconde (1 000 ms) décalées toutes les 500 ms. En entrée du modèle, nous avons combiné trois traitements du signal (MFCC, MFE et Spectrogram), ce qui produit 16 620 valeurs envoyées vers un réseau de neurones quantifié en int8 composé d'une couche dense de 20 neurones, d'un Dropout à 0,1, d'une couche dense de 10 neurones et de 6 classes en sortie. Ce réseau a été entraîné sur 600 cycles avec un taux d'apprentissage de 0,0005, des lots de 32 et 20 % de données réservées à la validation, puis complété par un bloc K-means chargé de repérer les sons anormaux.

Sur le jeu de validation, le modèle atteint une précision globale de 87,3 %, pour une perte de 0,28, une précision pondérée de 0,88, un rappel pondéré de 0,87 et un score F1 de 0,87. Edge Impulse estime l'exécution du réseau seul à 15 ms, pour une occupation mémoire de 17,5 Ko de RAM et 339,0 Ko de Flash.

<img width="750" alt="Screenshot 2026-12-17 084414" src="https://github.com/user-attachments/assets/5c54f4e1-ace1-4f92-940a-955bb5edaa7d" />

<img width="700" alt="Screenshot 2026-12-17 173739" src="https://github.com/user-attachments/assets/6641d4db-f18b-47bf-a447-aedc0486201c" />

<img width="700" alt="Screenshot 2026-12-17 173752" src="https://github.com/user-attachments/assets/5bcb3a05-683a-4836-be43-8e0c57f86b1e" />

| Classe réelle | BRUIT_AMBIANT | EXPIRATION | INSPIRATION | PSCHITT | TOUX | UNKNOWN | F1 Score |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| BRUIT_AMBIANT | 76,2 % | 0 % | 0 % | 0 % | 23,8 % | 0 % | 0,76 |
| EXPIRATION | 3,3 % | 93,3 % | 3,3 % | 0 % | 0 % | 0 % | 0,97 |
| INSPIRATION | 0 % | 0 % | 100 % | 0 % | 0 % | 0 % | 0,98 |
| PSCHITT | 0 % | 0 % | 0 % | 95 % | 5 % | 0 % | 0,95 |
| TOUX | 40 % | 0 % | 0 % | 10 % | 50 % | 0 % | 0,48 |
| UNKNOWN | n.d. | n.d. | n.d. | n.d. | n.d. | n.d. | n.d. |

En test, les trois sons qui servent à juger la qualité d'une prise sont très bien reconnus, puisque l'inspiration atteint 100 %, le pschitt 95 % et l'expiration 93,3 %, avec des groupes bien séparés sur le graphique Data Explorer. En revanche, la toux reste la classe la plus fragile : 40 % des toux sont prises pour du bruit ambiant, et 23,8 % du bruit ambiant est classé comme de la toux. Ces deux catégories regroupent en effet des sons très variés, et une toux brève ressemble facilement à d'autres bruits soudains, ce qui justifie pleinement le choix de n'activer l'alarme qu'après plusieurs toux rapprochées. On remarque enfin que la classe UNKNOWN ne contenait aucun échantillon en validation, si bien qu'on ne peut pas évaluer ses performances à ce stade.



---

### B. Modèle de risque physiologique : ESP32 n°1 (projet_2_iot_inferencing.h)

Ce second modèle prend deux mesures en entrée : le pouls et la SpO₂. L'objectif de nos essais n'était pas seulement d'obtenir la meilleure précision globale, mais surtout de limiter autant que possible les faux négatifs, c'est-à-dire les cas à risque classés à tort comme normaux.

| Essai | Jeu de données | Architecture | Accuracy | Loss | Rappel HIGH_RISK | Faux négatifs (HIGH → LOW) | F1 (HIGH / LOW) | AUC ROC | Retenu |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Essai 1 | Brut | 20 → Dropout 0.2 → 10 → 5 → Flatten | 67,7 % | 0,57 | 43,6 % | 56,4 % | 0,57 / 0,74 | 0,67 | Non |
| Essai 2 | Brut | 32 → 16 | 68,9 % | 0,58 | 51,3 % | 48,7 % | 0,62 / 0,74 | n.d. | Non |
| Essai 3 | Nettoyé | 32 → 16 → 8 (300 cycles, lr 0.0005) | 91,2 % | 0,23 | 85,7 % | 14,3 % | 0,90 / 0,92 | 0,91 | Oui |

<img width="700" alt="Screenshot 2026-12-17 122213" src="https://github.com/user-attachments/assets/7e5292e6-248d-44eb-b80c-3e0017295b66" />

<img width="700" alt="Screenshot 2026-12-17 120524" src="https://github.com/user-attachments/assets/100b0002-cb63-4294-8a38-2429a2f7f109" />

<img width="700" alt="Screenshot 2026-12-17 173703" src="https://github.com/user-attachments/assets/adfd35ef-7afa-4b3e-8240-e5d2363dae9c" />

<img width="520" alt="Screenshot 2026-12-17 123726" src="https://github.com/user-attachments/assets/5fc52002-2d34-49a7-8fbe-5c32d77ea3cd" />

Dans les deux premiers essais, modifier le nombre de couches ne suffisait pas : la précision plafonnait autour de 68 % parce que les deux classes se mélangeaient fortement dans les données brutes, comme le montre le Data Explorer où les points rouges et verts se superposent largement. C'est le nettoyage du jeu de données, associé à l'architecture 32 → 16 → 8, qui a fait passer la précision à 91,2 % (+22,3 points), avec une précision pondérée de 0,92, un rappel pondéré de 0,91 et un score F1 de 0,91 pour notre jeu de test. 

Concrètement, cette amélioration fut la cause d'un changement d'architecture dans notre logique ce qui nous a permis de prendre +23% d'accuracy mais nous avons tout de même un problème de détection pour la toux.

Malgré cette progression, 14,3 % des cas à risque restent classés comme normaux en validation. En testant directement le modèle exporté sur quelques valeurs choisies, on constate par ailleurs une limite très concrète : le modèle s'appuie surtout sur le pouls et tient trop peu compte de la SpO₂.

| Pouls | SpO₂ | Réponse du modèle seul | Avec le seuil fixe |
| :---: | :---: | :--- | :--- |
| 80 bpm | 98 % | Low_Risque | Normal |
| 120 bpm | 98 % | High_Risque | Risque |
| 80 bpm | 80 % | Low_Risque | Risque |

Ce troisième cas explique pourquoi la règle fixe « SpO₂ sous 92 % égale risque », codée directement dans l'ESP32, reste indispensable pour corriger ce biais du modèle. À la compilation, l'ensemble du programme de cette carte occupe environ 963 Ko de mémoire Flash (73 %) et 51 Ko de RAM (15 %).

---

## 6. Tests en temps réel

Nous avons testé l'ensemble du système le 17/12, entre 18h51 et 19h00, avec les deux ESP32 connectés simultanément au Raspberry Pi et bien affichés comme étant en ligne sur l'interface Node-RED.

Sur la partie matérielle, réseau et physiologique, toute la chaîne a fonctionné comme prévu. Les 5 appuis effectués sur le capteur de force ont tous été captés et horodatés au-dessus du seuil de 2000 (avec des valeurs relevées à 3136, 3141, 3003, 3107 et plus de 2000). L'oxymètre a affiché la consigne « Posez le doigt » lorsqu'aucun doigt n'était détecté (à 18:51:00 et 18:51:10), a basculé sur l'état Risque lors d'une situation anormale (à 18:51:49), puis est revenu à la normale avec des constantes stables de 96 bpm et 98 % de SpO₂ (à 18:58:10 et 18:58:17). L'alarme de toux répétée s'est également bien déclenchée à 18:51:19, tout en pouvant être coupée depuis le bouton d'acquittement du tableau de bord.

Côté performances embarquées, le tableau de bord relève un temps de calcul réel de 191 ms par son analysé. Un relevé sur le moniteur série montre que ce temps total d'environ 192 ms se décompose en 149 ms pour le traitement du signal (DSP) et 43 ms pour l'exécution du réseau de neurones. Ce résultat est nettement supérieur aux 15 ms estimés par Edge Impulse pour deux raisons : l'estimation ne couvre que le réseau sans les trois blocs de traitement audio (MFCC, MFE et Spectrogram), et le réseau lui-même s'exécute un peu plus lentement sur notre carte que prévu.

Sur les 60 derniers sons analysés pendant cette session, le système a relevé 70 % de bruit ambiant (42 sons), 22 % de résultats incertains restés sous le seuil de 60 % (13 sons) et 8 % de toux (5 détections autour de 64 %). En revanche, aucune des 5 prises effectuées n'a pu être validée en vert : toutes ont été classées « À corriger », dont 4 pour absence de souffle et 1 pour toux.

Comme la force d'appui était suffisante à chaque essai, c'est bien la reconnaissance de l'inspiration en conditions réelles qui a fait défaut. Aucune inspiration n'apparaît d'ailleurs dans les 60 derniers sons, alors même que cette classe atteignait 100 % en validation. Cet écart s'explique probablement par trois facteurs combinés : le bruit ambiant de la salle amplifié par le gain du microphone, la distance entre le capteur et la bouche pendant les manipulations, et la différence acoustique entre les sons des jeux d'entraînement et ceux captés par notre module MAX9814. De son côté, l'oxymètre reste lui aussi sensible aux petits mouvements du doigt pendant l'appui ; cela peut perturber temporairement l'état physiologique affiché, sans pour autant bloquer la validation de la prise.

---

## 7. Limites et pistes d'amélioration

Ces essais en conditions réelles mettent en évidence plusieurs limites concrètes sur lesquelles il est possible d'agir dans une prochaine version du prototype.

La priorité concerne la partie audio, puisque l'inspiration n'est pas encore reconnue de façon fiable hors laboratoire, que le microphone capte trop facilement le bruit de la pièce, que la toux reste fragile (50 % en validation) et que la classe UNKNOWN n'a pas pu être évaluée. Pour corriger ces points, il faudrait enregistrer nos propres sons directement avec le module MAX9814, dans différents environnements bruyants et avec plusieurs personnes, en ajoutant aussi des exemples variés pour la toux et les sons inconnus avant de réentraîner le modèle. Sur le plan matériel et algorithmique, rapprocher le microphone de l'embout buccal, ajuster plus finement son gain et ne conserver qu'un seul traitement audio comme le MFE permettrait à la fois d'améliorer la captation du souffle et de réduire fortement le temps de calcul de 191 ms.

Sur la partie physiologique, l'oxymètre reste sensible aux mouvements de la main lors de l'appui, et le modèle actuel accorde trop peu de poids à la SpO₂ face au pouls. Décaler la mesure juste avant ou juste après le geste éviterait une grande partie des artefacts, tandis que l'ajout d'exemples combinant une SpO₂ basse avec un pouls normal, ainsi qu'un suivi de l'évolution sur plusieurs secondes, rendrait le classifieur plus équilibré.

Enfin, pour passer d'un montage de démonstration sur plaques d'essai à un objet réellement portable, plusieurs évolutions matérielles s'imposent : intégrer l'électronique dans un boîtier imprimé en 3D alimenté par batterie, faire communiquer les deux ESP32 directement entre eux afin de réduire la dépendance au Wi-Fi et au Raspberry Pi, et ajouter un accéléromètre pour vérifier que l'utilisateur a bien secoué son inhalateur avant la prise.

Les seuils utilisés dans ce prototype (force, SpO₂ et confiance) ont été choisis uniquement pour la démonstration et n'ont aucune valeur médicale.