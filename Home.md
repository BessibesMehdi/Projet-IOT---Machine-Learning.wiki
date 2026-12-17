# Mini-projet Systèmes Embarqués Biomédicaux 2025

Système de monitoring biomédical qui cherche à reproduire le fonctionnement d'un inhalateur basé sur deux cartes ESP32 et un Raspberry Pi 4.
Les ESP32 mesurent le pouls, la SpO2 , la température et déterminent à l'aide d'un entrainement (machine learning) sur un micro si un individu utilise correctement l'inhalateur en détectant si il tousse, inspire, expire, fait pschttt ou le bruit ambiant.

Puis publient les données sur un broker MQTT. Node-RED les traite et les affiche en temps réel sur un dashboard.

_Documentation rédigée par ARRAS AMIR-MEHDI BESSIBES- BADR EDDINE JAID._

## Sommaire
