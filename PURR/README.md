# PURR

**Protected USB Remote Relay** : utilise une clé USB de licence depuis un autre PC, par le réseau ou par Internet.

![PURR](captures/serveur.png)

## Télécharger

**[Télécharger PURR 0.5.0](https://github.com/lightman-hub/CatSuite/releases/tag/purr-v0.5.0)**, dans la rubrique « Assets » en bas de la page.

| Fichier | Pour |
|---|---|
| `PURR-…-installation.exe` | installe le serveur, le client ou les deux, avec leur pilote USB |
| `PURR-Serveur-…-portable.exe` | le PC où les clés sont branchées : un seul fichier, à lancer directement |
| `PURR-Client-…-portable.exe` | le PC qui a besoin d'une clé : un seul fichier, à lancer directement |

Windows 10 (version 1903 ou plus récente) et Windows 11, 64 bits. Tout ce qu'il faut est dans le programme.

Le programme n'est pas signé auprès de Microsoft, Windows prévient donc à la première ouverture : « Informations complémentaires », puis « Exécuter quand même ».

`SHA256.txt` donne l'empreinte de chaque fichier. Les fichiers `.sig` servent à PURR pour vérifier ses mises à jour : inutile de les télécharger.

## Ce que fait PURR

- Le serveur montre les clés branchées. Rien n'est partagé tant que tu ne l'as pas coché.
- Le client se connecte avec un code, puis prend et rend les clés permises.
- Des profils choisissent qui a droit à quelle clé.
- L'accès par Internet est intégré : ni VPN, ni port à ouvrir sur la box.
- Tout est chiffré d'un bout à l'autre, et un accès se retire en un clic.

**Une clé sert à une seule personne à la fois.** PURR ne multiplie pas une licence. Vérifie que ta licence autorise l'usage à distance.

**Avant d'installer le client** : son pilote coupe quelques secondes tous les appareils USB du PC, puis demande un redémarrage. Jamais en plein show, ni pendant une copie de fichiers.

## Mises à jour et vie privée

Au démarrage, PURR regarde sur cette page si une version plus récente existe. Rien n'est téléchargé sans toi, et jamais rien n'est remplacé pendant qu'une clé est prêtée ou utilisée. Tu peux aussi chercher toi-même, ou couper ce contrôle, dans « Paramètres ».

Quand l'accès par Internet est ouvert, la liaison passe si besoin par les relais publics d'[iroh](https://www.iroh.computer). Ils ne voient que des données chiffrées.

## In English

PURR shares USB license dongles from one Windows PC to another, over a local network or the Internet, one user at a time. Interface in French. [Download PURR](https://github.com/lightman-hub/CatSuite/releases/tag/purr-v0.5.0).

---

Logiciel propriétaire, tous droits réservés. Le code source de PURR n'est pas publié. PURR contient les installateurs officiels, non modifiés, de deux logiciels libres : [usbipd-win](https://github.com/dorssel/usbipd-win) (GPL 3) et [usbip-win2](https://github.com/vadimgrn/usbip-win2) (BSD). Toutes les licences sont dans `Licences.txt`, joint à chaque version.
