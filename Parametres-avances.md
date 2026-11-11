# Paramètres avancés

Accès : **Paramètres → Appareils et services → Schneider Odace SFSP → Configurer → Paramètres avancés**.

<img src="images/menu-parametre-avance.png" alt="Menu Paramètres avancés" width="480">

## Clé Jeedom, MAC du contrôleur et méthode d'émission

La clé et la MAC servent à signer les trames envoyées aux modules. Un module associé n'obéit qu'aux trames signées avec la clé et la MAC en vigueur au moment de son association.

<img src="images/menu-cle-jeedom-mac.png" alt="Clé Jeedom, MAC du contrôleur et méthode d'émission" width="480">

| Champ | Description |
|-------|-------------|
| Clé Jeedom | Clé d'association de 24 caractères hexadécimaux. Générée aléatoirement à l'ajout de l'intégration. |
| MAC du contrôleur BLE | Adresse utilisée pour signer les trames, au format `AA:BB:CC:DD:EE:FF`. Lue automatiquement sur l'adaptateur ou l'ESP32. |
| Méthode d'émission | `hcitool` ou `Noyau Linux`. Affiché seulement pour un contrôleur Bluetooth local. Voir [ci-dessous](#méthode-démission). |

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

### Méthode d'émission

Ce réglage ne concerne que le [mode local](Controleur-Bluetooth#mode-local-hci). Il n'apparaît pas en mode ESPHome.

| Méthode | Fonctionnement |
|---------|----------------|
| `hcitool` (par défaut) | Méthode d'origine, héritée du plugin Jeedom. L'intégration envoie des commandes directement à l'adaptateur, en coupant l'écoute Bluetooth de Home Assistant le temps de l'émission (environ 0,6 seconde). |
| `Noyau Linux` (expérimentale, depuis la version 2.2.0) | L'intégration confie la trame au noyau, par le canal que BlueZ utilise lui-même. L'écoute n'est pas interrompue et le noyau choisit seul entre Bluetooth 4 et Bluetooth 5. `hcitool` reste utilisé pour les trames d'association (voir ci-dessous). |

Avec la méthode Noyau Linux :

- si l'émission échoue, la commande est rejouée par `hcitool` et un avertissement `émission par le noyau en échec, repli sur hcitool` apparaît dans les journaux ;
- l'état de l'interface est lu par le noyau, qui sert aussi à la rallumer si elle est éteinte ;
- l'annonce est émise avec une adresse aléatoire, ce que les modules acceptent pour une commande ;
- les **trames d'association** partent par `hcitool`, avec l'adresse réelle de l'adaptateur : un module ne répond pas à une trame d'association émise avec une adresse aléatoire (constaté en version 2.2.0, corrigé en 2.2.1). Si `hcitool` est absent, l'intégration essaie en dernier recours une annonce connectable par le noyau, qui utilise l'adresse réelle ; ce repli n'a pas encore été vérifié sur matériel.

La méthode Noyau Linux a été validée sur des modules `dcl`, avec un adaptateur USB Bluetooth 4. Elle a vocation à devenir la méthode par défaut : les retours sont les bienvenus, sur d'autres modules et d'autres adaptateurs, par une [issue](https://github.com/slemeur91/odace_sfsp/issues). Le service [`test_send`](Services#test_send) fournit la trace à joindre ; avec `ac: pair`, il permet aussi de [tester l'association](Services#tester-lassociation) par chaque méthode.

Changer de méthode recharge l'intégration. Les associations ne sont pas touchées.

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
