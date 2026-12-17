# Inhalateur Connecté – Suivi de l'Asthme (IoT & TinyML)

_Documentation rédigée par ARRAS AMIR – MEHDI BESSIBES – BADR EDDINE JAID._

## Sommaire
1. [Introduction et objectif du projet](#1-introduction-et-objectif-du-projet)
2. [Architecture réseau et communication MQTT](#2-architecture-réseau-et-communication-mqtt)
3. [Matériel et fonctionnement du système](#3-matériel-et-fonctionnement-du-système)
4. [Fonctionnement et tableau de bord Node-RED](#4-fonctionnement-et-tableau-de-bord-node-red)
5. [Comparaison des modèles et résultats Edge Impulse](#5-comparaison-des-modèles-et-résultats-edge-impulse)
6. [Tests en temps réel](#6-tests-en-temps-réel)
7. [Limites et pistes d'amélioration](#7-limites-et-pistes-damélioration)

---

## 1. Introduction et objectif du projet

Ce projet s'inscrit dans le domaine de l'IoT et des systèmes embarqués biomédicaux, avec pour objectif d'accompagner les personnes asthmatiques dans l'utilisation quotidienne de leur inhalateur.

Dans la pratique, l'efficacité d'une prise dépend beaucoup de la manière dont le geste est effectué, car il faut appuyer sur la cartouche tout en inspirant au bon moment pour que le produit atteigne correctement les poumons. En parallèle, suivre le rythme cardiaque et le taux d'oxygène dans le sang permet de repérer plus rapidement une crise naissante ou un effet secondaire du traitement, comme une accélération inhabituelle du pouls.

Pour répondre à ce besoin, nous avons conçu un prototype d'inhalateur connecté reposant sur deux cartes ESP32 et sur deux petits modèles d'intelligence artificielle embarquée (TinyML via Edge Impulse).

Concrètement, le dispositif détecte chaque appui mécanique sur la cartouche afin de compter les doses, tout en écoutant la respiration en continu pour reconnaître plusieurs sons clés : l'inspiration, l'expiration, le pschitt, la toux, le bruit ambiant et les sons inconnus, complétés par un score d'anomalie.

En complément, le système mesure le pouls (BPM) et la saturation en oxygène (SpO₂) afin d'évaluer le niveau de risque du patient, tout en s'appuyant sur un seuil de sécurité fixe sur la SpO₂. L'utilisateur reçoit ainsi un retour immédiat grâce à trois LEDs et un buzzer, tandis que toutes les données remontent en direct sur un tableau de bord Node-RED qui conserve l'historique, affiche des statistiques et gère les alarmes.

Sur le plan technique, l'ensemble tourne sur deux cartes ESP32 (WROOM-32) programmées en C++ depuis Arduino IDE. Les deux modèles d'IA (projet_iot_micro_inferencing.h pour l'audio et projet_2_iot_inferencing.h pour le pouls et la SpO₂) ont été entraînés sur Edge Impulse puis exportés au format léger Quantized int8 (via EON™ Compiler), afin de tenir dans la mémoire limitée des microcontrôleurs.

Enfin, les échanges passent par un réseau Wi-Fi local (iot) grâce au protocole MQTT et au broker Mosquitto installé sur un Raspberry Pi 4 (172.18.32.40:1883), qui héberge également l'interface Node-RED.

---

## 2. Architecture réseau et communication MQTT

<img width="450" alt="Gemini_Generated_Image_4ffbcfd00440d790" src="https://github.com/user-attachments/assets/7184d062-0ea4-4e7c-992b-5a486ff01924" />

Notre prototype repose sur deux microcontrôleurs indépendants qui communiquent uniquement par le réseau, sans aucun fil entre eux, ce qui facilite le montage et répartit la charge de calcul.

Le premier ESP32 (sketch_esp2_freq_card.ino, connecté sous l'identifiant inhalateur-capteurs) gère le capteur de force, l'oxymètre, le modèle de détection de risque, les trois LEDs ainsi que le buzzer.

Le second ESP32 (sketch_iot_esp1_micro.ino, identifié par inhalateur-audio-<MAC>) est entièrement consacré au microphone, ce qui lui permet d'enregistrer et de classifier les sons en boucle à 8 000 Hz sans ralentir la lecture des autres capteurs.

Au centre de cette architecture, le Raspberry Pi 4 (172.18.32.40:1883) fait tourner le broker Mosquitto et Node-RED. L'ESP32 capteurs s'abonne directement au topic inhalateur/audio pour croiser instantanément l'appui et la respiration, pendant que Node-RED sauvegarde l'historique dans un fichier, repère les épisodes de toux répétées et pilote l'arrêt des alarmes.

Pour rendre la connexion plus fiable pendant les tests, nous avons ajouté plusieurs réglages sur les deux cartes. La mémoire dédiée aux paquets MQTT a été portée à 768 octets (mqtt.setBufferSize(768)), car le message JSON envoyé par l'ESP32 audio contient toutes les probabilités et dépasse la limite de 256 octets prévue par défaut.

Chaque carte intègre aussi un suivi automatique de présence (mécanisme *Last Will*) qui publie « en ligne » dès la connexion et bascule sur « hors ligne » en cas de coupure imprévue, une vérification qui est complétée côté Node-RED.

Nous avons enfin désactivé la mise en veille du Wi-Fi sur l'ESP32 audio (WiFi.setSleep(false)), généré un identifiant unique à partir de son adresse MAC pour éviter tout conflit sur le broker, et limité le délai d'attente réseau à 2 secondes côté capteurs afin que le programme reste toujours réactif.

### Cartographie des topics MQTT

| Topic | Émetteur → Récepteur | Format / Contenu |
| :--- | :--- | :--- |
| inhalateur/audio | ESP32 audio → ESP32 capteurs & Node-RED | JSON : classe, score, micro, anomalie, probas, dsp, classification |
| inhalateur/audio/etat | ESP32 audio (LWT) → Node-RED | « en ligne » / « hors ligne » (*retained*) |
| inhalateur/capteurs | ESP32 capteurs → Node-RED (1 s) | JSON : force, doses, bpm, spo2, classe, confiance, risque |
| inhalateur/capteurs/etat | ESP32 capteurs (LWT) → Node-RED | « en ligne » / « hors ligne » (*retained*) |
| inhalateur/conseil | ESP32 capteurs → Node-RED | Messages d'événements (Bonne prise, Dose perdue..., Risque detecte...) |
| inhalateur/alarme | Node-RED (LED Pilotage) → ESP32 capteurs | « ON » (alarme toux répétée) / autre valeur pour désactiver |
| inhalateur/acquittement | Node-RED (Acquittement) → ESP32 capteurs | Coupe le buzzer d'alerte (silence = true) |

---

## 3. Matériel et fonctionnement du système

### Photos des montages réels

#### Montage ESP32 n°1 – Capteurs physiologiques, force, LEDs et buzzer

<img width="420" alt="IMG_7878" src="https://github.com/user-attachments/assets/c09a41dc-4fe1-449d-bfc7-de62df409355" />

Sur cette grande plaque d'essai, la carte FireBeetle ESP32 est reliée à l'ensemble des composants de mesure et d'alerte. L'oxymètre DFRobot muni de sa sangle velcro est installé en haut, le capteur de force Gravity se trouve en bas à gauche, et les trois LEDs (jaune, rouge et verte) protégées par leurs résistances accompagnent le buzzer eKeyes placé en bas pour offrir un retour visuel et sonore immédiat.

#### Montage ESP32 n°2 – Microphone (MAX9814)

<img width="520" alt="IMG_7879" src="https://github.com/user-attachments/assets/b85ce46b-8ce0-4769-8c3c-f2feddd83d73" />

Ce second montage, beaucoup plus compact, dédie une deuxième carte FireBeetle ESP32 uniquement au microphone MAX9814. Isoler l'audio de cette manière permet de garder un échantillonnage continu propre et évite que les calculs d'IA sonore ne perturbent le fonctionnement de l'oxymètre ou du capteur de force.

### Récapitulatif du câblage

#### ESP32 n°1 – Capteurs, alertes et IA physiologique (sketch_esp2_freq_card.ino)

| Composant | Modèle | Broche / Bus | Rôle |
| :--- | :--- | :--- | :--- |
| Capteur de force | DFRobot Gravity Thin Film Pressure Sensor V1 | IO36 (ADC1) | Détection de l'appui mécanique et comptage des doses |
| Oxymètre & pouls | DFRobot Heart Rate & Oximeter V1.0.0 | IO25 (SDA) / IO26 (SCL) – I2C (0x57) | Mesure du BPM et de la SpO₂ toutes les 4 s |
| Buzzer | eKeyes | IO18 | Bip de validation (1500 Hz) et alarme risque (2600 Hz) |
| LED verte | LED + résistance | IO5 | Validation d'une bonne prise (fixe 5 s) |
| LED rouge | LED + résistance | IO13 | Fixe : prise en cours / Clignotante : mauvais geste (3 s) |
| LED jaune | LED + résistance | IO27 | Clignotante (300 ms) : alerte risque ou toux répétée |

#### ESP32 n°2 – Acquisition audio et IA embarquée (sketch_iot_esp1_micro.ino)

| Composant | Modèle | Broche / Bus | Rôle |
| :--- | :--- | :--- | :--- |
| Microphone AGC | MAX9814 | IO34 (ADC1) | Échantillonnage audio continu à 8 000 Hz (gain logiciel à 16) |

### Comment le système réagit

Lorsqu'un patient utilise l'inhalateur, l'ESP32 capteurs détecte un appui dès que la mesure du capteur de force dépasse 2000, ce qui ajoute une dose au compteur. Pour éviter qu'un seul appui ne soit compté deux fois de suite, la pression doit ensuite redescendre sous 1500 avant qu'une nouvelle prise puisse être enregistrée.

Si l'ESP32 audio a déjà reconnu une inspiration dans les deux secondes qui précèdent l'appui, la prise est validée immédiatement. Dans le cas contraire, la LED rouge reste allumée en continu pendant cinq secondes pour laisser au patient le temps d'inspirer correctement.

Dès qu'une inspiration est reconnue dans ce délai, la LED verte s'allume pendant cinq secondes, le buzzer émet un petit bip de confirmation (1500 Hz pendant 150 ms) et le message « Bonne prise » est publié en MQTT. En revanche, si le micro capte une expiration pendant l'appui (« N'expirez pas : inspirez en appuyant ») ou si aucun souffle valide n'arrive au bout des cinq secondes (« Dose perdue : recommencez en inspirant »), la LED rouge clignote pendant trois secondes pour avertir l'utilisateur.

En parallèle de la prise, l'oxymètre surveille régulièrement l'état de la personne. Lorsqu'aucun doigt n'est posé sur le capteur (BPM ou SpO₂ nul ou négatif), le système reste sur l'état EN_ATTENTE afin d'éviter toute prédiction inutile et toute fausse alerte.

Dès qu'une mesure valide est disponible, le modèle d'IA évalue toutes les quatre secondes la paire BPM et SpO₂ pour classer la situation en High_Risque ou Low_Risque. L'état est alors jugé préoccupant si le modèle annonce High_Risque avec au moins 60 % de confiance, ou si la saturation en oxygène descend sous 92 % grâce à notre seuil de sécurité fixe.

Le retour à la normale demande à la fois un classement Low_Risque et une SpO₂ d'au moins 94 %. Afin qu'un simple mouvement du doigt ne déclenche pas d'alerte par erreur, le programme attend deux mesures identiques d'affilée avant de changer d'état.

Une fois le risque confirmé, la LED jaune clignote toutes les 300 ms et le buzzer sonne chaque seconde (2600 Hz pendant 400 ms) jusqu'à ce que l'utilisateur coupe le son depuis Node-RED. Cette même LED jaune s'allume aussi lorsque Node-RED signale des toux répétées sur le topic inhalateur/alarme.

---

## 4. Fonctionnement et tableau de bord Node-RED

### Vue développeur du flux Node-RED

<img width="680" alt="xxxxxx" src="https://github.com/user-attachments/assets/37eaf97f-56a2-458c-bef8-a58b0e6a7cfb" />

Dans l'éditeur Node-RED, les données entrantes sont d'abord récupérées par les deux blocs MQTT Micro et Capteurs, puis elles traversent la fonction Filtrer avant d'être triées par le bloc Quel ESP32 ? vers la branche dédiée à chaque carte.

En parallèle, deux blocs de surveillance (Micro en ligne ? et Capteurs en ligne ?) vérifient que les deux ESP32 continuent bien d'envoyer des messages et mettent à jour en direct les indicateurs ESP32 micro et ESP32 capteurs sur le tableau de bord.

Une fois les flux séparés, chaque branche remplit un rôle précis. Côté audio, la fonction Derniers sons alimente l'affichage Son détecté ainsi que le Tableau des sons, tandis que côté physiologique, Lire les capteurs actualise la zone État de la personne.

Pour évaluer chaque prise, la fonction Calculer la prise croise les informations envoyées par les deux ESP32 et transmet chaque événement à Rapport des prises. Ce bloc met à jour la Dernière prise et le Tableau des prises, tout en enregistrant l'historique sur le disque grâce au bloc Enregistrer.

Ainsi, au redémarrage de Node-RED, le bloc Au démarrage recharge automatiquement les anciennes prises avec Relire l'historique, et le bouton Effacer l'historique permet de vider le tableau et d'effacer le fichier via Supprimer le fichier.

Sur la partie graphique, la fonction Dessiner les camemberts rassemble les résultats issus des sons et des prises afin de construire les trois diagrammes circulaires (Camembert prises, Camembert erreurs et Camembert sons).

Enfin, le bas du flux gère la sécurité et l'interface : le bloc Alarme surveille le flux audio, le Bouton Pilotage et la Remise à zéro pour mettre à jour le Bandeau alarme et piloter la LED jaune de l'ESP32 capteurs via LED Pilotage. Le bouton Arrêter les alarmes envoie quant à lui le signal d'Acquittement pour couper le buzzer, et le bloc Style (couleurs) harmonise les couleurs et la mise en page du tableau de bord.

### Interface utilisateur (Dashboard)

Le tableau de bord a été pensé en deux vues complémentaires : une première vue centrée sur l'instant présent pour guider le patient pendant la prise, et une seconde vue orientée bilan pour consulter facilement les tendances et l'historique sur la durée.

#### Vue temps réel et gestion des alarmes

<img width="750" alt="unknown" src="https://github.com/user-attachments/assets/d94c1ffb-c61d-4608-901d-f53df50f6914" />

#### Vue bilan statistique et historique

<img width="750" alt="ddddd" src="https://github.com/user-attachments/assets/3c6ac502-0ce8-4fc4-81cd-e5a1e915f9b6" />

---

## 5. Comparaison des modèles et résultats Edge Impulse

### A. Modèle Audio – ESP32 n°2 (projet_iot_micro_inferencing.h)

Pour permettre à l'ESP32 de distinguer les différents sons autour de l'inhalateur, nous avons découpé le signal enregistré à 8 000 Hz en fenêtres d'une seconde (1 000 ms) décalées toutes les 500 ms.

En entrée du modèle, nous avons combiné trois traitements sonores (MFCC, MFE et Spectrogram), ce qui produit un total de 16 620 valeurs transmises à un réseau de neurones léger au format Quantized int8.

Ce réseau enchaîne une couche dense de 20 neurones, un Dropout de 0.1 pour limiter le surapprentissage, une seconde couche de 10 neurones et 6 classes en sortie. Il a été entraîné sur 600 cycles (taux d'apprentissage de 0.0005, 20 % de données réservées à la validation et lots de 32), avec un bloc K-means ajouté pour repérer les sons inhabituels.

Sur le jeu de validation, ce modèle atteint une précision globale de 87,3 %, avec une perte (loss) de 0,28, une précision pondérée de 0,88, un rappel pondéré de 0,87 et un score F1 de 0,87. D'après les estimations d'Edge Impulse (EON™ Compiler), l'exécution du réseau seul demande 15 ms de calcul pour une empreinte mémoire de 17,5 Ko en RAM et 339,0 Ko en mémoire Flash.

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
| UNKNOWN | — | — | — | — | — | — | — |

La matrice de confusion montre que les trois sons les plus utiles pour évaluer la qualité d'une prise sont très bien reconnus en validation : l'inspiration monte à 100 %, le pschitt à 95 % et l'expiration à 93,3 %. Ce résultat se confirme visuellement sur le graphique *Data Explorer*, où leurs groupes de points sont nettement séparés les uns des autres.

En revanche, la classe toux reste beaucoup plus fragile : 40 % des échantillons de toux sont confondus avec du bruit ambiant, tandis que 23,8 % du bruit ambiant est classé à tort comme de la toux.

C'est précisément ce constat qui nous a conduits à ne déclencher l'alarme dans Node-RED qu'après plusieurs toux répétées, afin d'éviter les alertes intempestives, tout en gardant à l'esprit que la classe UNKNOWN ne comportait aucun exemple dans le jeu de validation.

---

### B. Modèle Risque Physiologique – ESP32 n°1 (projet_2_iot_inferencing.h)

Pour le modèle embarqué sur l'ESP32 capteurs, nous avons testé plusieurs architectures simples prenant deux mesures en entrée (le BPM et la SpO₂, toujours au format Quantized int8).

Nous avons d'abord mené nos essais sur des données brutes, puis après un nettoyage complet du jeu de données, afin de conserver la configuration qui offre la meilleure précision tout en ratant le moins possible de cas High_Risque.

| Essai | Jeu de données | Architecture | Accuracy | Loss | Rappel HIGH_RISK | Faux négatifs (HIGH → LOW) | F1 (HIGH / LOW) | AUC ROC | Retenu |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Essai 1 | Brut (high_risk / low_risk) | 20 → Dropout 0.2 → 10 → 5 → Flatten | 67,7 % | 0,57 | 43,6 % | 56,4 % | 0,57 / 0,74 | 0,67 | Non |
| Essai 2 | Brut (high_risk / low_risk) | 32 → 16 | 68,9 % | 0,58 | 51,3 % | 48,7 % | 0,62 / 0,74 | — | Non |
| Essai 3 | Nettoyé (clean) | 32 → 16 → 8 (300 cycles, lr 0.0005) | 91,2 % | 0,23 | 85,7 % | 14,3 % | 0,90 / 0,92 | 0,91 | Oui |

<img width="700" alt="Screenshot 2026-12-17 122213" src="https://github.com/user-attachments/assets/7e5292e6-248d-44eb-b80c-3e0017295b66" />

<img width="700" alt="Screenshot 2026-12-17 120524" src="https://github.com/user-attachments/assets/100b0002-cb63-4294-8a38-2429a2f7f109" />

<img width="700" alt="Screenshot 2026-12-17 173703" src="https://github.com/user-attachments/assets/adfd35ef-7afa-4b3e-8240-e5d2363dae9c" />

<img width="520" alt="Screenshot 2026-12-17 123726" src="https://github.com/user-attachments/assets/5fc52002-2d34-49a7-8fbe-5c32d77ea3cd" />

Les deux premiers essais montrent qu'un simple ajustement des couches ne suffisait pas, puisque la précision restait bloquée autour de 68 % à cause d'un fort mélange entre les deux classes dans les données brutes. On le voit très clairement sur le *Data Explorer*, où les points rouges et verts se superposent largement.

C'est véritablement le nettoyage du jeu de données, associé à l'architecture 32 → 16 → 8, qui a fait bondir les résultats en portant la précision à 91,2 % (+22,3 points), avec une précision pondérée de 0,92, un rappel pondéré de 0,91 et un score F1 de 0,91.

Malgré cette nette progression, il reste tout de même 14,3 % de cas à risque classés à tort comme normaux lors de la validation, ce qui confirme l'intérêt de garder notre règle de sécurité fixe (SpO₂ inférieure à 92 %) directement dans le code de l'ESP32.

---

## 6. Tests en temps réel

Nous avons réalisé une session complète de tests en conditions réelles le 17/12 entre 18h51 et 19h00, avec nos deux cartes ESP32 connectées simultanément au Raspberry Pi et bien affichées comme étant en ligne sur le tableau de bord Node-RED.

Sur la partie mécanique et physiologique, toute la chaîne a fonctionné comme attendu. Les 5 appuis effectués sur le capteur de force ont tous été détectés et horodatés au-dessus du seuil de 2000, avec des valeurs relevées à 3136, 3141, 3003, 3107 et plus de 2000.

De son côté, l'oxymètre a correctement affiché la consigne « Posez le doigt » en l'absence de contact (à 18:51:00 et 18:51:10), est passé sur l'état Risque lors d'une situation anormale (à 18:51:49), puis est revenu sur un état Normal avec des constantes stables de 96 bpm et 98 % de SpO₂ (à 18:58:10 et 18:58:17). L'alarme « Toux répétée » s'est également bien déclenchée à 18:51:19, avec la possibilité de l'acquitter directement depuis le bouton de l'interface.

Côté audio, le tableau de bord a mesuré un temps de calcul réel de 191 ms sur l'ESP32 (par exemple avec 97 % de confiance sur du bruit ambiant), ce qui est nettement plus élevé que les 15 ms estimés par Edge Impulse pour le réseau de neurones seul.

Cet écart s'explique par le temps dont a besoin le microcontrôleur pour calculer simultanément les trois traitements du signal (MFCC, MFE et Spectrogram sur 16 620 valeurs) avant même d'exécuter la classification. Sur les 60 derniers sons analysés pendant l'essai, le système a relevé 70 % de Bruit ambiant (42 détections), 22 % d'Incertain (13 sons restés sous le seuil de 60 %, comme 54 % ou 59 %) et 8 % de Toux (5 détections autour de 64 %).

En revanche, ces tests ont montré qu'allumer la LED verte pour valider une prise réussie reste très difficile en pratique, puisque les 5 prises réalisées durant cette session ont toutes été classées « À corriger » (80 % pour Aucun souffle et 20 % pour Toux).

Cette difficulté vient du fait que la validation complète demande d'obtenir au même moment une inspiration clairement reconnue par le microphone et un état physiologique Normal sur l'oxymètre. Or, nos deux capteurs se révèlent très sensibles hors laboratoire : le microphone capte facilement le bruit de fond de la salle avec son gain logiciel réglé à 16, tandis que les petits mouvements du doigt au moment d'appuyer sur la cartouche perturbent vite la lecture de l'oxymètre, ce qui rend très délicat le fait de réunir ces deux conditions propres au même instant.

---

## 7. Limites et pistes d'amélioration

Ces essais en conditions réelles ont surtout mis en évidence la forte sensibilité de nos capteurs dès que l'on quitte un environnement parfaitement calme. Le microphone reste très exposé au bruit ambiant de la pièce et l'oxymètre perd vite en stabilité dès que la main bouge pendant l'appui, ce qui complique fortement la validation d'une prise en vert.

Sur la partie IA audio, cumuler trois traitements lourds (MFCC, MFE et Spectrogram) allonge le temps de calcul à 191 ms, la détection de la toux reste encore perfectible (50 % en validation) et la classe unknown n'a pas encore pu être évaluée. De plus, le prototype demeure monté sur deux plaques d'essai alimentées par câbles USB et dépend entièrement du Wi-Fi local ainsi que du Raspberry Pi pour faire communiquer les deux cartes.

Pour rendre le système plus fiable dans une prochaine version, plusieurs pistes concrètes se dégagent directement de ces constats.

Il serait d'abord judicieux de décaler la mesure de l'oxymètre juste avant ou juste après l'appui sur la cartouche, afin d'éviter que les mouvements du doigt ne faussent les valeurs pendant le geste, tout en ajustant plus finement le gain du microphone MAX9814 pour mieux isoler l'inspiration du bruit de fond.

Sur Edge Impulse, ne conserver qu'un seul traitement audio comme le MFE réduirait nettement le temps de calcul sous les 191 ms et rendrait l'écoute plus réactive, tandis qu'enrichir le jeu de données avec davantage d'enregistrements réels dans des lieux bruyants renforcerait les classes inspiration, toux et unknown.

Concernant le modèle physiologique, intégrer des mesures issues de plusieurs profils différents et observer l'évolution du pouls et de la SpO₂ sur plusieurs secondes permettrait d'affiner encore la détection de risque.

Enfin, pour se rapprocher d'un objet réellement utilisable au quotidien, l'électronique gagnerait à être intégrée dans un boîtier imprimé en 3D plaçant le microphone tout près de l'embout buccal, alimentée par une batterie et complétée par un accéléromètre capable de vérifier que le patient a bien secoué son inhalateur avant la prise.