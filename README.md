<p align="center">
  <img src="images/icone.png" width="140" alt="Icône d'Atelier Ampli">
</p>

<h1 align="center">Atelier Ampli</h1>

<p align="center">
  Ampli guitare et basse à lampes, simulé composant par composant.<br>
  Plugin <b>VST3</b> (Windows, macOS), <b>AU</b> (macOS) et application autonome.
</p>

<p align="center">
  <a href="https://github.com/BobFredGard/Atelier-Ampli/releases/latest"><b>⬇ Télécharger la dernière version</b></a>
</p>

![L'ampli, vue de face](images/ampli.jpg)

## En bref

- **Des lampes simulées pour de vrai** : préampli, réglages de tonalité, étage de
  puissance, transformateur et alimentation calculés à chaque échantillon. L'ampli
  chauffe, sature et s'affaisse quand on attaque fort, comme un vrai.
- **10 amplis** réglés sur des enregistrements d'amplis réels, plus un ampli à
  réglage libre :
  Mésa Bougie (clair, crunch, saturé), Bognard (clair, crunch), Soldat-No lead,
  Marshmal 50 W, Finder Champignon 5 W, Vosges AC15, Tiny Terrier 1 W.
- **34 préréglages** en 10 genres : clair et jazz, funk et soul, country et surf,
  blues, rock, hard rock, métal, planant, fuzz et psyché, basse.
- **20 pédales** à placer dans l'ordre voulu en les faisant glisser.
- **Prise de son** : enceinte, haut-parleur, deux micros placés à la souris, pièce.
- **Interface 2D ou 3D**, du petit écran à la 4K. Fonctionne **sans internet**.
- **Mise à jour automatique** : rien à faire, la nouvelle version s'installe toute seule.

## Le pédalier

Porte anti-bruit, compresseur, overdrive, drive transparent, fuzz, chorus, phaser,
flanger, trémolo, écho, réverb, et 9 autres au rangement (boost, distorsion, fuzz
au germanium, fuzz à l'octave, vibe, égaliseur, écho à bande, réverb à ressorts…).

![Le pédalier](images/pedalier.jpg)

## L'arrière et l'enceinte

| Arrière de l'ampli | Enceinte et micros |
|---|---|
| ![Arrière de l'ampli](images/arriere.jpg) | ![Enceinte et micros](images/enceinte.jpg) |

Enceintes de 1×12 à 4×12 et 1×15, micros dynamique, ruban ou statique, cabine,
studio ou salle. On peut aussi charger sa propre réponse d'enceinte.

## En 3D

| Ampli | Pédalier |
|---|---|
| ![Ampli en 3D](images/ampli-3d.jpg) | ![Pédalier en 3D](images/pedalier-3d.jpg) |

## Installation

Sur la page [**Versions**](https://github.com/BobFredGard/Atelier-Ampli/releases/latest),
prendre l'installateur de son système.

### Windows 10 et 11 (64 bits)

1. Télécharger **`Atelier-Ampli-windows-installateur.exe`** et le lancer.
2. Si Windows avertit (« Windows a protégé votre ordinateur ») : *Informations
   complémentaires*, puis *Exécuter quand même*. L'installateur n'est pas signé.
3. Relancer le logiciel de musique et lui faire rechercher les nouveaux plugins.

Le plugin VST3 va dans `C:\Program Files\Common Files\VST3\`, l'application dans
le menu Démarrer. Pour une latence faible dans l'application : bouton **Audio…**,
choisir **ASIO** (pilote de l'interface audio, ou ASIO4ALL).

Désinstaller : Paramètres > Applications > Atelier Ampli.

### macOS 11 ou plus récent (Apple Silicon et Intel)

1. Télécharger **`Atelier-Ampli-mac-installateur.pkg`** et l'ouvrir.
2. La première fois, macOS refuse de l'ouvrir (pas de certificat Apple) :
   Réglages Système > Confidentialité et sécurité > **Ouvrir quand même**, en bas.
3. Suivre l'installateur. Aucun mot de passe n'est demandé.

Le VST3 et l'AU vont dans `~/Library/Audio/Plug-Ins/`, l'application dans
`~/Applications`. Au premier lancement, accepter l'accès au **micro** : c'est
l'entrée de l'interface audio.

### Installation à la main

Les fichiers `.zip` de la page des versions contiennent les mêmes plugins, avec un
`LISEZMOI` qui explique où les copier.

## Mise à jour

Rien à faire. À chaque ouverture, le plugin regarde s'il existe une version plus
récente sur cette page et l'installe sans rien demander. La version installée
s'affiche dans la barre du haut, à côté du logo ; le bouton **Atelier** permet de
vérifier tout de suite.

- **Windows** : les fichiers sont remplacés quand le logiciel de musique et
  l'application sont fermés.
- **macOS** : les plugins sont remplacés tout de suite (les recharger),
  l'application à sa fermeture.

## État du projet

Version de test, en cours de mise au point. Le code source n'est pas publié ici :
ce dépôt ne contient que les fichiers à installer.

Les noms des amplis sont des clins d'œil : aucun lien avec les fabricants.
