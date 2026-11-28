# EasyCon

> Programme de contrôle automatisé pour Nintendo Switch — Permet des fonctionnalités Pokémon comme l'éclosion d'œufs entièrement automatique et le relâchement en masse.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![.NET](https://img.shields.io/badge/.NET-10.0-purple.svg)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-blue.svg)](https://github.com/dotnet/core)

## Présentation du projet

EasyCon (伊机控/yī-jī-kòng) est un programme puissant de contrôle automatisé pour Nintendo Switch qui permet un contrôle entièrement automatisé de la console Switch grâce à un langage de script personnalisé, la reconnaissance d'images et la technologie de manette virtuelle.

### Captures d'écran du projet

![image-20220108012539217](https://s2.loli.net/2022/01/08/fZGywpk3mIh5Yde.png)
![image-20220108012549502](https://s2.loli.net/2022/01/08/SlCY95UFXJiIbuL.png)

## Caractéristiques techniques

- **Manette virtuelle** — Simule parfaitement les opérations d'une vraie manette avec une précision temporelle de l'ordre de la milliseconde.
- **Reconnaissance d'images** — Correspondance de modèles basée sur OpenCV et reconnaissance optique de caractères (OCR) prenant en charge la prise de décision intelligente.
- **Langage de script maison** — Simple et facile à apprendre, prenant en charge une logique complexe et le débogage en temps réel.
- **Multiplateforme** — Prend en charge Windows, Linux et macOS, avec deux interfaces : GUI et CLI.

### Description des modes d'exécution

**Mode en ligne** (recommandé pour les débutants)
- Contrôle le microcontrôleur via l'ordinateur ; le script s'exécute sur l'ordinateur.
- Affiche l'exécution en temps réel afin de voir chaque étape.
- Prend en charge la manette virtuelle, permettant de contrôler directement la Switch depuis l'ordinateur.
- Idéal pour le débogage et l'apprentissage, avec une prise en main intuitive et conviviale.

**Mode gravure** (recommandé pour les utilisateurs avancés)
- Écrit le programme sur le microcontrôleur par câble USB ; le script s'exécute directement sur le microcontrôleur.
- Ne nécessite pas de rester connecté à l'ordinateur pendant l'exécution et fonctionne de manière autonome.
- Prend en charge les scripts à efficacité maximale pour des performances optimales.
- Idéal pour les tâches d'automatisation de longue durée.

**Mode firmware** (adapté à certains scénarios spécifiques)
- Permet de flasher manuellement le microcontrôleur après avoir généré le fichier de firmware.
- Convient lorsqu'aucun câble USB-TTL n'est disponible.
- Fonctions similaire au mode gravure, avec un déploiement flexible.

## Scénarios d'utilisation

**Série Pokémon** : Éclosion d'œufs entièrement automatique, relâchement par lot, recherche d'objets en raid Dynamax, avance d'images (*frame skipping*), *soft-reset* (SL) de faisceaux violets, minage automatique, Tour de combat, etc.

**Série Monster Hunter** : Farm automatique de talismans, farm automatique de statistiques/attributs d'équipement.

<b><img alt="Amiibo" width=6% align="bottom" src="https://web.archive.org/web/20180613215039im_/https://e3.nintendo.com/assets/logos/amiibo-logo.svg"></b> : Émulation des amiibos, téléchargement et envoi des fichiers NFC `.bin` vers la console.

**Autres jeux** : Automatisation générique des boutons pour adapter diverses actions répétitives via des scripts personnalisés.

## 📚 Documentation principale

- **[Démarrage rapide](./docs/GETTING_STARTED.md)** — Tutoriel d'installation convivial pour les débutants
- **[Architecture système](./docs/Framework.md)** — Pile technologique et conception de l'architecture système
- **[Syntaxe des scripts](./docs/Script.md)** — Documentation complète de la syntaxe du langage de script ECS
- **[Centre de documentation](./docs/README.md)** — Navigation complète dans la documentation technique

## 🤝 Contribuer

Toutes les formes de contribution sont les bienvenues ! Qu'il s'agisse de signalements de bugs, de suggestions de fonctionnalités ou de soumissions de code.

- 📋 [Guide de contribution](./CONTRIBUTING.md)
- 🐛 [Signalement de problèmes](https://github.com/EasyConNS/EasyCon/issues)

## 📝 Licence open source

Ce projet est distribué sous la licence GNU General Public License v3.0.

- Consultez le fichier [LICENSE](LICENSE) pour plus de détails.

## 👥 Équipe du projet

- **Mainteneurs** : [ca1e](https://github.com/ca1e) (maintenance actuelle), [elmagnifico](https://github.com/elmagnificogi)
- **Auteur original** : [nukieberry (Língluò)]  (https://github.com/nukieberry)

## 🔧 Support matériel

- **Firmware du microcontrôleur** : [EasyMCU](https://github.com/EasyConNS/EasyMCU) — Prend en charge les microcontrôleurs compatibles tels qu'ESP32, Arduino, etc.
- **[Description du jeu d'instructions](https://docs.qq.com/sheet/DZm1ydlZadkpncUNo?c=A88A0AZ0)** — Documentation complète du jeu d'instructions de la machine virtuelle

---

<div align="center">
**Rendre l'automatisation des jeux plus simple** 🎮✨
**Dernière mise à jour** : 16 avril 2026
**Traduction** : 27 novembre 2026  
</div>
