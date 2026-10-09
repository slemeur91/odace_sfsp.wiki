# Paramètres avancés

Accès : **Paramètres → Appareils et services → Schneider Odace SFSP → Configurer → Paramètres avancés**.

<img src="images/menu-parametre-avance.png" alt="Menu Paramètres avancés" width="480">

## Clé Jeedom et MAC du contrôleur

Ces deux valeurs servent à signer les trames envoyées aux modules. Un module associé n'obéit qu'aux trames signées avec la clé et la MAC en vigueur au moment de son association.

<img src="images/menu-cle-jeedom-mac.png" alt="Clé Jeedom et MAC du contrôleur" width="480">

| Champ | Description |
|-------|-------------|
| Clé Jeedom | Clé d'association de 24 caractères hexadécimaux. Générée aléatoirement à l'ajout de l'intégration. |
| MAC du contrôleur BLE | Adresse utilisée pour signer les trames, au format `AA:BB:CC:DD:EE:FF`. Lue automatiquement sur l'adaptateur ou l'ESP32. |

L'écran affiche les valeurs actuelles. Un champ laissé vide n'est pas modifié. L'intégration se recharge après validation.

### Quand modifier ces valeurs

| Situation | Action |
|-----------|--------|
| [Migration depuis Jeedom](Migration-depuis-Jeedom) | Saisir la clé et la MAC de l'installation Jeedom |
| Remplacement de l'adaptateur ou de l'ESP32 | Remettre la MAC de l'ancien contrôleur pour conserver les associations |
| MAC affichée `00:00:00:00:00:00` ou inconnue | Saisir la MAC réelle du contrôleur |
| Réinstallation de Home Assistant | Remettre la clé et la MAC d'origine |

La MAC saisie n'a pas besoin d'être celle de l'adaptateur réellement branché : c'est ce qui permet de changer de matériel sans réassocier.

Modifier la clé alors que des modules sont déjà associés impose de les réassocier tous. Noter la clé en lieu sûr : elle est indispensable pour restaurer une installation.

## Export et import des modules

Cet écran sauvegarde et restaure la liste des modules, au format JSON.

<img src="images/menu-export-import.png" alt="Export et import des modules" width="480">

### Exporter

Le champ **Export** contient la liste actuelle, une ligne par module. La copier et la conserver dans un fichier.

```json
"943a00": {"uuid": "943a00", "mac": "60:C0:BF:30:2B:16", "model": "switch", "name": "Interrupteur de l'armoire de toilette"},
"123b00": {"uuid": "123b00", "mac": "60:C0:BF:30:2B:75", "model": "switch", "name": "Interrupteur du plafonnier"},
```

### Importer

Coller la liste dans le champ **Import** et valider. Deux écritures sont acceptées :

- les lignes telles que produites par l'export ;
- un objet JSON complet, entouré d'accolades.

Règles appliquées :

| Cas | Résultat |
|-----|----------|
| UUID déjà présent | Ligne ignorée, le module existant n'est pas modifié |
| UUID invalide (autre que 6 caractères hexadécimaux) | Ligne ignorée |
| Type inconnu | Ligne ignorée |
| Nom vide | Nom automatique `Odace SFSP <type> <uuid>` |
| Champ Import vide | Rien n'est importé |

Types acceptés : `dcl`, `switch`, `shutter`, `generic`, `plug`, `scene`.

Le bilan de l'import (modules ajoutés, ignorés, invalides) est écrit dans les journaux de Home Assistant.

### Ce que l'import ne fait pas

L'import crée les appareils et les entités, sans envoyer de trame d'association. Il convient donc à deux cas :

- les modules sont **déjà associés** avec la clé et la MAC configurées : migration depuis Jeedom, restauration, nouvelle instance Home Assistant ;
- vous voulez **pré-renseigner** les noms, puis associer chaque module ensuite. Voir [Réassocier un module](Gestion-des-modules#réassocier-un-module).

## Sauvegarde complète

Pour pouvoir reconstruire l'installation à l'identique, conserver trois éléments :

1. la clé Jeedom ;
2. la MAC du contrôleur ;
3. l'export des modules.

Les sauvegardes de Home Assistant les contiennent déjà. Cette copie séparée sert en cas de réinstallation sans sauvegarde.
