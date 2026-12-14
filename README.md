# Filora

Filora est un logiciel pour dessiner des patrons de crochet maille par maille : une grille, une palette de couleurs de laine, des motifs à réutiliser, puis un PDF à imprimer pour travailler.

Il fonctionne entièrement hors ligne, sous **Windows**, **macOS** et **Linux**. Ce dépôt contient seulement les installeurs.

## ⬇️ Télécharger

👉 **[Dernière version](https://github.com/Youenn24/filora-releases/releases/latest)**, puis, dans la section **Assets** en bas de la page, choisissez **un seul** fichier selon votre ordinateur :

| Votre ordinateur                                           | Fichier à télécharger          |
| ---------------------------------------------------------- | ------------------------------ |
| **Windows** (10 ou 11)                                     | `Filora-x.y.z-x64.exe`         |
| **Mac** avec puce Apple (M1, M2, M3, M4…)                  | `Filora-x.y.z-arm64.dmg`       |
| **Mac** avec processeur Intel                              | `Filora-x.y.z-x64.dmg`         |
| **Linux** : Ubuntu, Debian, Linux Mint…                    | `Filora-x.y.z-amd64.deb`       |
| **Linux** : autres distributions (Fedora, Arch, openSUSE…) | `Filora-x.y.z-x86_64.AppImage` |

`x.y.z` est le numéro de version, par exemple `1.0.1`.

**Puce Apple ou Intel ?** Menu › **À propos de ce Mac** : la ligne **Puce** indique « Apple M… », la ligne **Processeur** indique « Intel ».

**Les autres fichiers** (`.zip`, `.yml`, `.blockmap`) servent aux mises à jour automatiques : inutile de les télécharger.

## Installer

### Windows

1. Lancez `Filora-x.y.z-x64.exe`.
2. Si Windows affiche **« Windows a protégé votre ordinateur »**, cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Ce message apparaît pour tout logiciel sans certificat payant.
3. Suivez l'installeur : vous pouvez choisir le dossier. Filora apparaît ensuite dans le menu Démarrer et sur le bureau.

### Mac

1. Ouvrez le `.dmg` et glissez **Filora** dans le dossier **Applications**.
2. Lancez Filora depuis Applications. Filora n'a pas de certificat Apple (payant), donc macOS bloque le premier lancement :
   - message **« Apple n'a pas pu vérifier… »** : ouvrez **Réglages Système › Confidentialité et sécurité**, puis cliquez sur **Ouvrir quand même** en bas de la page ;
   - message **« Filora est endommagée et ne peut pas être ouverte »** : l'application n'est pas abîmée, macOS bloque seulement un fichier téléchargé. Ouvrez le **Terminal** (dans Applications › Utilitaires), collez cette commande puis appuyez sur Entrée :
     ```bash
     xattr -cr /Applications/Filora.app
     ```
     Relancez ensuite Filora.
3. C'est à refaire après chaque installation d'un nouveau `.dmg`.

### Linux

**Ubuntu, Debian, Linux Mint** (`.deb`) : double-cliquez sur le fichier pour l'ouvrir avec l'installeur de logiciels, ou bien, dans un terminal :

```bash
sudo apt install ./Filora-x.y.z-amd64.deb
```

**Autres distributions** (`.AppImage`) : rendez le fichier exécutable, puis lancez-le. Clic droit › Propriétés › Permissions › **Autoriser l'exécution**, ou bien :

```bash
chmod +x Filora-x.y.z-x86_64.AppImage
./Filora-x.y.z-x86_64.AppImage
```

## Mises à jour

Au démarrage, Filora vérifie s'il existe une nouvelle version sur cette page. Rien n'est téléchargé sans votre accord, et rien d'autre n'est envoyé.

- **Windows et Linux** : quand une version est disponible, une indication apparaît en bas à droite de la fenêtre. Filora télécharge la mise à jour et l'installe au redémarrage.
- **Mac** : Filora ouvre cette page. Téléchargez le nouveau `.dmg` et remplacez l'application, puis refaites l'étape du premier lancement si macOS bloque.

La vérification se désactive sur l'écran d'accueil de Filora (**Rechercher les mises à jour au démarrage**). Sans connexion internet, Filora fonctionne normalement.

## Vos fichiers

- **Projets** : fichiers `.crochet.json`, enregistrés là où vous le choisissez. En cas de fermeture inattendue, Filora propose de récupérer le travail non enregistré au lancement suivant.
- **Motifs de la bibliothèque** : rangés par Filora dans ses propres données ; ils s'échangent sous forme de fichiers `.motif.json` (menu de chaque motif › Exporter, et bouton d'import en haut de la bibliothèque).

Mettre à jour ou désinstaller Filora ne touche ni à vos projets ni à vos motifs.

## Désinstaller

- **Windows** : Paramètres › Applications › Filora › Désinstaller.
- **Mac** : glissez Filora d'Applications vers la Corbeille.
- **Linux** : `sudo apt remove filora` pour le `.deb`, ou supprimez simplement le fichier `.AppImage`.
