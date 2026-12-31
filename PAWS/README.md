# PAWS

**Power Allocation Worksheet System** : la répartition électrique d'un spectacle, de l'armoire jusqu'à l'étiquette.

![PAWS](captures/armoires.png)

## Télécharger

**[Télécharger PAWS 3.7.1](https://github.com/lightman-hub/CatSuite/releases/tag/paws-v3.7.1)**, dans la rubrique « Assets » en bas de la page.

| Fichier | Pour |
|---|---|
| `PAWS-…-installation.exe` | Windows 10 et 11 : s'installe dans Program Files, ou dans le dossier de ton choix |
| `PAWS-…-portable.exe` | Windows 10 et 11 : un seul fichier, à lancer directement, même depuis une clé USB |
| `PAWS-…-mac-AppleSilicon.zip` | Mac à puce Apple (M1 et suivantes), macOS 12 ou plus récent *(3.7.1 bientôt, la [3.7.0](https://github.com/lightman-hub/CatSuite/releases/tag/paws-v3.7.0) en attendant)* |

Le programme n'est pas signé, le système prévient donc à la première ouverture :
- **Windows** : « Informations complémentaires », puis « Exécuter quand même » ;
- **Mac** : « Terminé », puis Réglages Système > Confidentialité et sécurité > « Ouvrir quand même ».

`SHA256.txt` donne l'empreinte de chaque fichier. Les fichiers `.sig` servent à PAWS pour vérifier ses mises à jour : inutile de les télécharger.

## Ce que fait PAWS

- Armoires, Socapex, Harting et PC16 : charge de chaque phase et de chaque circuit, alertes de surcharge.
- Câblage et torons, avec la liste de sortie du dépôt.
- Patch DMX, import et export CSV.
- Récapitulatif et étiquettes, imprimés directement ou enregistrés en PDF. Étiqueteuses Brother QL et DYMO LabelWriter.
- Bibliothèque de plus de 830 appareils, mise à jour à part, à laquelle tu ajoutes les tiens. Import GDTF.
- Projets et bibliothèque où tu veux : ordinateur, clé USB, disque réseau.
- Interface en français et en anglais.

## Mises à jour et vie privée

Au démarrage, PAWS regarde sur cette page si une version ou une bibliothèque d'appareils plus récente existe. Rien n'est envoyé sur toi ni sur tes projets. Pour te montrer ce qui change, PAWS télécharge la nouvelle bibliothèque (environ 30 Ko), mais rien n'est installé sans toi. Tu peux aussi chercher toi-même, ou couper ce contrôle, dans Paramètres > Mises à jour.

Les versions « bibliothèque » de la page de téléchargement sont pour PAWS lui-même : il n'y a rien à installer à la main. Les projets restent chez toi.

## In English

PAWS plans show power distribution: distros, cabling, looms, DMX patch and labels. Windows and Apple Silicon Mac, interface in French and English. [Download PAWS](https://github.com/lightman-hub/CatSuite/releases/tag/paws-v3.7.1).

---

Logiciel propriétaire, tous droits réservés. Le code source n'est pas publié. Les licences des composants libres utilisés sont dans `Licences.txt`, joint à chaque version.
