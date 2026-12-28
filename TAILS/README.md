# TAILS

**Truck Arrangement and Intelligent Loading System** : le plan de chargement des camions d'un spectacle, du premier flightcase à la dernière étiquette.

![TAILS](captures/plan-3d.png)

## Télécharger

**[Télécharger TAILS 3.4.0](https://github.com/lightman-hub/CatSuite/releases/tag/tails-v3.4.0)**, dans la rubrique « Assets » en bas de la page.

| Fichier | Pour |
|---|---|
| `TAILS-…-installation.exe` | Windows 10 et 11 : s'installe pour ton compte, sans droits d'administrateur |
| `TAILS-…-portable.exe` | Windows 10 et 11 : un seul fichier, à lancer directement, même depuis une clé USB |
| `TAILS-…-mac-AppleSilicon.zip` | Mac à puce Apple (M1 et suivantes), macOS 12 ou plus récent |

Le programme n'est pas signé, le système prévient donc à la première ouverture :
- **Windows** : « Informations complémentaires », puis « Exécuter quand même » ;
- **Mac** : « Terminé », puis Réglages Système > Confidentialité et sécurité > « Ouvrir quand même ».

`SHA256.txt` donne l'empreinte de chaque fichier. Les `.sig` servent à TAILS pour vérifier ses mises à jour, tu n'en as pas besoin.

## Ce que fait TAILS

- Range les flightcases dans un ou plusieurs camions, en tenant compte des priorités de déchargement, du poids et de l'équilibre.
- Refuse ce qui ne se fait pas en vrai : roues dans le vide, grande caisse sur une petite, caisse fragile écrasée.
- Vues 3D, de dessus et de côté, à ajuster à la souris ; déroulé étape par étape pour l'équipe au quai.
- Arrimage : load bars, straps à poser, points à vérifier.
- Plan de chargement et étiquettes, imprimés directement ou enregistrés en PDF. Étiqueteuses Brother QL et DYMO LabelWriter.
- Import de listes Excel et CSV, bibliothèque de flightcases et de camions.
- Interface en français et en anglais, en métrique ou en impérial.

## Mises à jour et vie privée

Au démarrage, TAILS regarde sur GitHub si une version plus récente existe, et propose « Mettre à jour » ou « Plus tard ». Si tu acceptes, il la télécharge, vérifie sa signature, enregistre ton chargement et se relance ; si elle ne démarre pas, l'ancienne revient. Rien n'est envoyé sur toi ni sur tes chargements, et rien n'est téléchargé sans toi. Tu peux aussi chercher toi-même, ou couper ce contrôle, dans Paramètres > Mises à jour. Les chargements restent sur ton ordinateur.

## In English

TAILS plans how flightcases are loaded into trucks: automatic packing with real-world rules, 3D and 2D views, step-by-step loading, securing, plans and labels. Windows and Apple Silicon Mac, French and English, metric and imperial. It updates itself, only when you say so. [Download TAILS](https://github.com/lightman-hub/CatSuite/releases/tag/tails-v3.4.0).

---

Logiciel propriétaire, tous droits réservés. Le code source n'est pas publié. Les licences des composants libres utilisés sont dans `Licences.txt`, joint à chaque version.
