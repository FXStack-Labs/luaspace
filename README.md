# LuaSpace

L'éditeur de code pour les serveurs FiveM et RedM. Gratuit, en français et en anglais, sous Windows, macOS et Linux.

**[Télécharger la dernière version](../../releases/latest)** · [English](#english)

## Quel fichier prendre

| Système                                 | Fichier                              |
| --------------------------------------- | ------------------------------------ |
| Windows, 64 bits                        | `LuaSpace_<version>_x64-setup.exe`   |
| macOS, puce Apple (M1 ou plus récente)  | `LuaSpace_<version>_aarch64.dmg`     |
| Ubuntu 24.04, Debian 13 ou plus récents | `luaspace_<version>_amd64.deb`       |
| Autre Linux récent, 64 bits             | `luaspace_<version>_x86_64.AppImage` |

Il n'y a pas de version pour les Mac Intel.

## Première ouverture

LuaSpace n'a pas encore de certificat d'éditeur, et ton système te demande donc de confirmer. Télécharge-le seulement ici.

- **Windows** : si « Windows a protégé votre ordinateur » s'affiche, clique sur « Informations complémentaires », puis « Exécuter quand même ».
- **macOS** : glisse LuaSpace dans Applications et ouvre-le. Ferme le message, puis va dans Réglages Système, « Confidentialité et sécurité », et clique sur « Ouvrir quand même ».
- **Debian et Ubuntu** : `sudo apt install ./luaspace_*_amd64.deb`
- **AppImage** : `chmod +x luaspace_*.AppImage`, puis ouvre le fichier.

## Vérifier un téléchargement

Chaque version a son fichier `SHA256SUMS`. Mets-le à côté de l'installateur, puis :

```bash
# Linux
sha256sum --check --ignore-missing SHA256SUMS
# macOS
shasum -a 256 --check --ignore-missing SHA256SUMS
```

```powershell
# Windows : compare avec la ligne de SHA256SUMS
Get-FileHash .\LuaSpace_*_x64-setup.exe -Algorithm SHA256
```

## Mises à jour

LuaSpace cherche une nouvelle version une fois par jour et te montre ce qu'elle apporte avant de t'envoyer ici. Pour l'arrêter ou recevoir les bêtas : Réglages, page Mises à jour.

## Un problème, une idée

[Ouvre un ticket](../../issues/new), en français ou en anglais. Donne ta version de LuaSpace et ton système, et relis ce que tu colles : un ticket est public, alors pas de clé de licence ni de mot de passe.

Ce dépôt ne contient que les installateurs, pas le code source. [Licence](LICENSE).

---

## English

The code editor for FiveM and RedM servers. Free, in English and French, on Windows, macOS and Linux.

**[Download the latest version](../../releases/latest)**

| System                             | File                                 |
| ---------------------------------- | ------------------------------------ |
| Windows, 64-bit                    | `LuaSpace_<version>_x64-setup.exe`   |
| macOS, Apple silicon (M1 or later) | `LuaSpace_<version>_aarch64.dmg`     |
| Ubuntu 24.04, Debian 13 or later   | `luaspace_<version>_amd64.deb`       |
| Other recent Linux, 64-bit         | `luaspace_<version>_x86_64.AppImage` |

There is no version for Intel Macs.

LuaSpace has no publisher certificate yet, so your system asks you to confirm the first time. Only download it from here.

- **Windows**: if "Windows protected your PC" appears, click "More info", then "Run anyway".
- **macOS**: drag LuaSpace to Applications and open it. Close the message, then go to System Settings, "Privacy & Security", and click "Open Anyway".
- **Debian and Ubuntu**: `sudo apt install ./luaspace_*_amd64.deb`
- **AppImage**: `chmod +x luaspace_*.AppImage`, then open the file.

To check a download, put `SHA256SUMS` next to it and run the command above for your system.

LuaSpace looks for a new version once a day and shows you what it brings before sending you here. To turn this off or get betas: Settings, Updates page.

Found a problem? [Open an issue](../../issues/new) with your LuaSpace version and your system. Issues are public: leave out license keys and passwords.

This repository only holds the installers, not the source code. [License](LICENSE).
