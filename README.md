# MultiTraducteur

Traducteur de phonie radioamateur développé par **F4LPS**, pour **Windows et Linux (64 bits)** : il écrit ce que dit l'OM, indique son indicatif, son pays et sa langue, traduit, et met votre réponse (écrite ou dictée) dans sa langue.

Ce dépôt ne contient que les installateurs (page [Releases](../../releases)) : le code n'est pas publié.

## En option

- **Texte sans attendre la pause** : pour un OM qui parle longtemps sans s'arrêter, le texte arrive toutes les 5 à 10 secondes.
- **Sous-titres** : la traduction ligne par ligne dans une fenêtre à part, toujours au-dessus, avec transparence du fond, taille du texte, couleur du texte et du fond réglables.

## Installation

| Système | Fichier à télécharger dans [Releases](../../releases) |
|---|---|
| Windows 10 / 11 (64 bits) | `MultiTraducteur_Setup_X.Y.Z.exe`, sans droits administrateur |
| Linux (Ubuntu 22.04, Debian 12, Mint 21 ou plus récent) | `multitraducteur_X.Y.Z_amd64.deb` (`sudo apt install ./multitraducteur_X.Y.Z_amd64.deb`) ou `MultiTraducteur-X.Y.Z-x86_64.AppImage` (rendre exécutable, puis lancer) |

**Linux** : la voix est écrite par le processeur, même avec une carte NVIDIA. C'est plus lent et moins précis que sous Windows avec cette carte. Pour écouter ce que joue le PC, il faut `pulseaudio-utils`.

## Mise en route

1. Installer et lancer le programme.
2. La première fois, télécharger les moteurs proposés par le programme (environ 4 Go sous Windows avec une carte graphique NVIDIA, 3 Go sinon). Ceux du traducteur de [MultiRemote](https://github.com/f4lps/MultiRemote) sont repris s'ils sont à leur emplacement habituel.
3. Choisir le **Son à écouter** : l'entrée d'une carte son (poste, récepteur) ou ce que joue le PC (WebSDR, SDR, MultiRemote).
4. Cliquer sur **Écouter et traduire**.

Ni le son ni les textes ne partent sur internet. Le programme ne commande pas le poste et ne passe jamais en émission. Avec du souffle ou du fading il y a des erreurs : vérifier toujours l'indicatif.

La reconnaissance de la voix est faite par whisper.cpp, la traduction par llama.cpp avec le modèle Gemma, téléchargés depuis leurs sites d'origine.

---

**English** — MultiTraducteur writes the voice heard on the amateur bands, gives the callsign, the country and the language, translates it, and puts your answer, typed or dictated, in the language of the other operator. Windows 10 / 11 and Linux (Ubuntu 22.04, Debian 12 or later), 64 bits. It listens to a sound card or to what the PC plays (WebSDR, SDR). 3 to 4 GB are downloaded on the first run; afterwards neither the sound nor the texts leave the PC. Download the installer from the [Releases](../../releases) page.

MultiTraducteur · F4LPS
