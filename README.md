<img src="plugin/ressources/icone.png" width="128" align="right" alt="Icône">

# Atelier Ampli

Ampli guitare et basse à lampes, simulé composant par composant : préampli,
tone stack, étage de puissance push-pull, transformateur de sortie, alimentation,
pédalier et enceinte. Plugin **VST3** (Windows et macOS), **AU** (macOS) et
application autonome, avec une interface en 2D ou en 3D.

![L'ampli](docs/images/ampli.jpg)

## Ce qu'il contient

- **Moteur à circuits** : les étages à triodes et à pentodes sont résolus par la
  méthode nodale DK (Newton à chaque échantillon), avec courant de grille,
  effet Miller, saturation du transformateur et affaissement de l'alimentation.
- **10 canaux calibrés** sur des enregistrements entrée/sortie d'amplis réels
  (clair, crunch, saturé, lead, petits amplis), plus un canal à réglage libre.
- **34 préréglages** classés en 10 genres : clair et jazz, funk et soul, country
  et surf, blues, rock, hard rock, métal, planant et ambiance, fuzz et psyché, basse.
- **Pédalier** de 20 pédales : 11 sur la planche (porte anti-bruit, compresseur,
  overdrive, drive transparent, fuzz, chorus, phaser, flanger, trémolo, écho,
  réverb) et 9 au rangement (boost, distorsion, fuzz au germanium, fuzz à
  l'octave, vibe, égaliseur, écho à bande, réverb à ressorts…). Ordre libre,
  glisser-déposer.
- **Prise de son** : enceinte (1×12 à 4×12, 1×15), haut-parleur, deux micros
  (dynamique, ruban, statique) placés à la souris, pièce (cabine, studio, salle),
  ou réponse d'enceinte personnelle.
- **Interface** en 2D ou en 3D, de 640 × 413 jusqu'à la 4K, plein écran,
  toute la largeur de l'écran. Fonctionne **sans internet**.
- Interrupteurs **MARCHE** et **JEU** (veille) : chauffe des lampes et coupure
  de la haute tension, comme sur un vrai ampli.

| Pédalier | Arrière |
|---|---|
| ![Pédalier](docs/images/pedalier.jpg) | ![Arrière de l'ampli](docs/images/arriere.jpg) |

| Enceinte | Vue 3D |
|---|---|
| ![Enceinte](docs/images/enceinte.jpg) | ![Ampli en 3D](docs/images/ampli-3d.jpg) |

![Pédalier en 3D](docs/images/pedalier-3d.jpg)

## Installation

Page des versions : [github.com/BobFredGard/Atelier-Ampli/releases](https://github.com/BobFredGard/Atelier-Ampli/releases), dernière version : prendre l'installateur.

### Windows 10 et 11 (64 bits)

`Atelier-Ampli-windows-installateur.exe` : installe le VST3 dans
`C:\Program Files\Common Files\VST3\`, l'application dans `Program Files`
(menu Démarrer), puis relancer le logiciel de musique et lui faire rechercher
les nouveaux plugins. Désinstallation : Paramètres > Applications.
Non signé : SmartScreen peut avertir (« Informations complémentaires », puis
« Exécuter quand même »). Bouton « Audio… » de l'application : choisir ASIO
(pilote de l'interface audio, ou ASIO4ALL) pour une latence faible.

### macOS 11 ou plus récent (Apple Silicon et Intel)

`Atelier-Ampli-mac-installateur.pkg` : installe, pour l'utilisateur seul et sans
mot de passe, le VST3 et l'AU (`~/Library/Audio/Plug-Ins/`) et l'application
(`~/Applications`). Sans certificat Apple, macOS refuse d'abord de l'ouvrir :
Réglages Système > Confidentialité et sécurité > « Ouvrir quand même » (en bas),
une seule fois. Les fichiers installés ne sont plus bloqués.

Au premier lancement, accepter l'accès au micro (c'est l'entrée de l'interface
audio). En cas de refus : Réglages Système > Confidentialité et sécurité > Micro.
Dans un logiciel de musique, c'est lui qui doit avoir cet accès.

Les zip restent sur la page (installation à la main, voir `LISEZMOI` dedans) :
c'est eux que la mise à jour automatique télécharge.

## Mise à jour automatique

Les versions à installer sont publiées dans le dépôt public
[BobFredGard/Atelier-Ampli](https://github.com/BobFredGard/Atelier-Ampli/releases)
(fichiers à installer seulement ; le code reste ici, privé). Aucun jeton.

À chaque ouverture, le plugin regarde la dernière version ; si elle est plus
récente, il l'installe aussitôt, sans rien demander. Sous Windows, les fichiers
sont remplacés dès que le plugin n'est plus chargé (fermeture du logiciel de
musique et de l'application) ; sous macOS, tout de suite pour les plugins (les
recharger), à la fermeture pour l'application. Installé par l'installateur, rien
ne demande de droits d'administrateur. Journal : `maj.log` dans le dossier de données
(`%APPDATA%\Atelier Ampli\` ou `~/Library/Application Support/Atelier Ampli/`).

## Compiler

Le plugin est en C++ avec JUCE 8 (récupéré par CMake) ; l'interface est la page
web de `interface/maquette`, embarquée dans le plugin.

```sh
# Windows (Visual Studio 2022 ; paquet NuGet WebView2, voir NOTES.md)
cmake -S plugin -B plugin/build -G "Visual Studio 17 2022" -A x64
cmake --build plugin/build --config Release
```

macOS : compilé par GitHub Actions (`.github/workflows/mac.yml`), binaire
universel. Une étiquette `v*` joint le zip macOS à la version du même nom.

## Organisation

| Dossier | Contenu |
|---|---|
| `*.py` (racine) | prototype Python : circuits, tone stack, étage de puissance, pédales, calibration |
| `plugin/` | plugin C++ : moteur, processeur, éditeur, tests |
| `interface/maquette/` | interface (HTML, Canvas 2D, Three.js) |
| `NOTES.md` | note de passation détaillée : modèles, mesures, choix, points ouverts |

## Licence

Usage personnel. JUCE est sous double licence (AGPLv3 ou licence commerciale) ;
voir NOTES.md avant toute diffusion publique. Polices (OFL 1.1) et Three.js
(MIT) : `interface/maquette/hors-ligne/LICENCES.txt`.
