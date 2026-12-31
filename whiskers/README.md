# WHISKERS

Le réseau d'un spectacle, dessiné, surveillé et configuré au même endroit.

![WHISKERS](captures/synoptique.png)

## Télécharger

**[Télécharger WHISKERS 1.2.1](https://github.com/lightman-hub/CatSuite/releases/tag/whiskers-v1.2.1)**, dans la rubrique « Assets » en bas de la page.

| Fichier | Pour |
|---|---|
| `WHISKERS-…-installation.exe` | Windows 10 et 11 : s'installe dans Program Files (Windows demande une autorisation administrateur) |
| `WHISKERS-…-portable.exe` | Windows 10 et 11 : un seul fichier, à lancer directement, même depuis une clé USB |
| `WHISKERS-…-mac-AppleSilicon.zip` | Mac à puce Apple (M1 et suivantes), macOS 12 ou plus récent |

Le programme n'est pas signé, le système prévient donc à la première ouverture :
- **Windows** : « Informations complémentaires », puis « Exécuter quand même » ;
- **Mac** : « Terminé », puis Réglages Système > Confidentialité et sécurité > « Ouvrir quand même ».

`SHA256.txt` donne l'empreinte de chaque fichier. Les fichiers `.sig` servent à WHISKERS pour contrôler ses mises à jour, tu n'en as pas besoin.

## Ce que fait WHISKERS

- **Synoptique** : équipements, liens, zones et racks. Export PNG, SVG, PDF et CSV.
- **Racks** : faces avant et arrière, poids et consommation.
- **Réseau** : surveillance par ping et SNMP, ports des switchs, découverte, vérification du câblage, alertes par mail, SMS ou notification.
- **Flux DMX** : réception Art-Net et sACN, routage et fusion, contrôle du multicast.
- **Configuration** des switchs, des nodes Art-Net et des équipements Luminex.
- Bibliothèque d'équipements, avec tes propres photos et dessins.
- Interface en français et en anglais.

## Mises à jour et vie privée

Au démarrage, WHISKERS regarde ici si une version plus récente existe et propose « Mettre à jour » ou « Plus tard ». Si tu acceptes, il télécharge la nouvelle version, contrôle sa signature, enregistre ton projet et se relance. Si la nouvelle version ne s'ouvre pas, l'ancienne revient. Rien n'est envoyé sur toi ni sur tes projets, et rien n'est téléchargé sans ton accord. Tu peux aussi chercher toi-même, ou couper ce contrôle, dans Paramètres > Mises à jour.

Les projets restent sur ton ordinateur, et les mots de passe des équipements y sont chiffrés.

## In English

WHISKERS draws, monitors and configures show networks: diagram, racks, SNMP monitoring, Art-Net and sACN reception and routing, switch and node configuration. Windows and Apple Silicon Mac, interface in French and English. WHISKERS offers its own signed updates at startup, never without asking. [Download](https://github.com/lightman-hub/CatSuite/releases/tag/whiskers-v1.2.1).

---

Logiciel propriétaire, tous droits réservés. Le code source n'est pas publié. Les licences des composants libres utilisés sont dans `Licences.txt`, joint à chaque version.
