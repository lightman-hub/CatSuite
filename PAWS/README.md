# PAWS

**Power Allocation Worksheet System** : la répartition électrique d'un spectacle, de l'armoire jusqu'à l'étiquette.

![PAWS](captures/armoires.png)

## Télécharger

**[Télécharger PAWS 3.6.0](https://github.com/lightman-hub/CatSuite/releases/tag/paws-v3.6.0)**, dans la rubrique « Assets » en bas de la page.

| Fichier | Pour |
|---|---|
| `PAWS-…-installation.exe` | Windows 10 et 11 : s'installe pour ton compte, sans droits d'administrateur |
| `PAWS-…-portable.exe` | Windows 10 et 11 : un seul fichier, à lancer directement, même depuis une clé USB |
| `PAWS-…-mac-AppleSilicon.zip` | Mac à puce Apple (M1 et suivantes), macOS 12 ou plus récent *(bientôt)* |

Le programme n'est pas signé, le système prévient donc à la première ouverture :
- **Windows** : « Informations complémentaires », puis « Exécuter quand même » ;
- **Mac** : « Terminé », puis Réglages Système > Confidentialité et sécurité > « Ouvrir quand même ».

`SHA256.txt` donne l'empreinte de chaque fichier. Les fichiers `.sig` servent à PAWS pour vérifier ses mises à jour : inutile de les télécharger.

## Ce que fait PAWS

- Armoires, Socapex, Harting et PC16 : charge de chaque phase et de chaque circuit, alertes de surcharge.
- Câblage et torons, avec la liste de sortie du dépôt.
- Patch DMX, import et export CSV.
- Récapitulatif et étiquettes, imprimés directement ou enregistrés en PDF. Étiqueteuses Brother QL et DYMO LabelWriter.
- Bibliothèque de plus de 830 appareils, import GDTF.
- Interface en français et en anglais.

## Mises à jour et vie privée

Au démarrage, PAWS regarde sur cette page si une version plus récente existe. Rien n'est envoyé sur toi ni sur tes projets, et rien n'est téléchargé sans toi. Tu peux aussi chercher toi-même, ou couper ce contrôle, dans Paramètres > Mises à jour. Les projets restent sur ton ordinateur.

## In English

PAWS plans show power distribution: distros, cabling, looms, DMX patch and labels. Windows (Apple Silicon Mac coming soon), interface in French and English. [Download PAWS](https://github.com/lightman-hub/CatSuite/releases/tag/paws-v3.6.0).

---

Logiciel propriétaire, tous droits réservés. Le code source n'est pas publié. Les licences des composants libres utilisés sont dans `Licences.txt`, joint à chaque version.
