# Migration depuis Jeedom

Une installation Jeedom équipée du plugin `beagle` peut être reprise telle quelle : **aucun module n'est à réassocier**, et il n'est pas nécessaire de conserver la clé Bluetooth de Jeedom.

## Pourquoi c'est possible

Un module Odace associé reconnaît son contrôleur à deux informations, toutes deux utilisées pour signer les trames :

- la **clé Jeedom**, propre à chaque installation ;
- l'**adresse MAC du contrôleur Bluetooth** utilisé lors de l'association.

L'intégration permet de saisir ces deux valeurs. Avec les valeurs de Jeedom, Home Assistant produit exactement les mêmes trames, y compris depuis un autre adaptateur ou un ESP32.

## Ce qu'il faut récupérer dans Jeedom

| Information | Où la trouver |
|-------------|---------------|
| Clé Jeedom | Dans les logs du plugin `beagle` |
| Adresse MAC du contrôleur Bluetooth | Dans la configuration ou les logs du plugin, ou sur le système avec `hciconfig` |
| Liste des modules | Pour chaque équipement : UUID, type et nom |

L'UUID affiché par Jeedom est au format attendu par l'intégration (format **logs/Jeedom**, ex. `9c0300`).

Relever ces informations **avant** d'arrêter Jeedom.

## Étapes

1. **Arrêter le démon `beagle`** de Jeedom, pour éviter que deux contrôleurs commandent les mêmes modules.
2. **Installer l'intégration** et ajouter un contrôleur Bluetooth, local ou ESP32 : voir [Installation](Installation) et [Contrôleur Bluetooth](Controleur-Bluetooth).
3. **Saisir la clé et la MAC de Jeedom** dans **Configurer → Paramètres avancés → Modifier la clé Jeedom / MAC contrôleur**. Voir [Paramètres avancés](Parametres-avances#clé-jeedom-et-mac-du-contrôleur).
4. **Importer les modules** dans **Configurer → Paramètres avancés → Exporter / Importer les modules**, au format ci-dessous.
5. **Tester** une commande sur un module de chaque type.

Faire l'étape 3 avant d'associer le moindre module : changer la clé plus tard obligerait à réassocier ceux qui l'ont été avec l'ancienne.

## Format d'import

Une ligne par module :

```json
"943a00": {"uuid": "943a00", "mac": "60:C0:BF:30:2B:16", "model": "switch", "name": "Interrupteur de l'armoire de toilette"},
"123b00": {"uuid": "123b00", "mac": "60:C0:BF:30:2B:75", "model": "dcl", "name": "Plafonnier de la salle de bain"},
"9c0300": {"uuid": "9c0300", "mac": "", "model": "shutter", "name": "Volet de la chambre"}
```

- `model` : `dcl`, `switch`, `shutter`, `generic`, `plug` ou `scene`.
- `mac` : adresse du module, facultative. Elle est complétée à la première trame reçue.
- `name` : facultatif, un nom automatique est attribué s'il est vide.

Le détail des règles d'import est dans [Paramètres avancés](Parametres-avances#export-et-import-des-modules).

## Correspondance des équipements

| Équipement Jeedom | Type | Entité Home Assistant |
|-------------------|------|-----------------------|
| Interrupteur | `switch` | `event` |
| DCL | `dcl` | `light` |
| Actionneur générique | `generic` | `switch` |
| Volet roulant | `shutter` | `cover` |
| Prise / faux-plafond | `plug` | `switch` |
| Scène | `scene` | `scene` |

Les scénarios Jeedom déclenchés par un interrupteur se recréent sous forme d'[automatisations](Automatisations).

## Si les commandes restent sans effet

Les états remontent mais les modules n'obéissent pas : la clé ou la MAC ne correspond pas à celles de Jeedom. Les revérifier dans les paramètres avancés, caractère par caractère.

En dernier recours, réassocier le module : voir [Gestion des modules](Gestion-des-modules#réassocier-un-module).
