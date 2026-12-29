# tryhackme-bounty-hacker
Documentation de mon premier CTF TryHackMe : reconnaissance, énumération, accès SSH et élévation de privilèges Linux.

TryHackMe - Bounty Hacker

Présentation du projet

Ce dépôt présente mon premier CTF réalisé sur TryHackMe : Bounty Hacker.

L'objectif était de découvrir une machine Linux, d'obtenir un premier accès utilisateur, puis de réaliser une élévation de privilèges jusqu'à l'accès root.

Ce laboratoire m'a permis de pratiquer différentes techniques de reconnaissance, d'énumération et d'exploitation dans un environnement contrôlé.

Objectifs :
- Découvrir les services exposés sur une machine.
- Réaliser une énumération réseau.
- Identifier des informations intéressantes dans des fichiers accessibles.
- Obtenir un accès SSH.
- Analyser les permissions Linux.
- Identifier une mauvaise configuration permettant une élévation de privilèges.

Outils utilisés :
- Nmap : Reconnaissance réseau et détection des services.
- Ping : Vérification de la connectivité.
- Firefox : Exploration du serveur Web.
- Curl : Analyse des réponses HTTP.
- Gobuster : Énumération Web.
- FTP : Exploration et récupération de fichiers.
- Hydra : Test de mots de passe sur SSH.
- SSH : Connexion à distance.
- GTFOBins : Rechereche de possibilités d'exploitation Linux.

Méthodologie
1. Reconnaissance
- Vérification de la connectivité avec Ping.
- Scan des ports avec Nmap.
- Identification des services FTP,SSH et HTTP.

2. Énumération
- Exploration du serveur HTTP.
- Recherche de répertoires avec Gobuster.
- Connexion FTP anonyme.
- Récupération et analyse de fichiers accessibles.

3. Accès initial
- Identification d'un nom d'utilisateur potentiel.
- Test des identifiants sur SSH dans le laboratoire.
- Connexion avec un compte utilisateur standard.

4. Élévation de privilèges
- Vérification des permissions avec sudo -l
- Recherche des fichiers possédant le bit SUID.
- Identification d'une mauvaise configuration concernant la commande TAR.
- Consultation de GTFOBins.
- Obtention et vérification des privilèges root.

Bilan personnel :

Ce premier CTF m'a permis de pratiquer une première chaîne complète de pentest Linux, de la reconnaissance jusqu'à l'élévation de privilèges.
J'ai également appris à analyser des pistes lorsqu'une première méthode ne donne rien.

Mon objectif pour les prochains laboratoires est de gagner en autonomie et d'améliorer mon raisonnement technique.
