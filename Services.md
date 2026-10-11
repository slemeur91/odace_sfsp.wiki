# Services

L'intégration expose six actions dans le domaine `odace_sfsp`. Elles sont utilisables depuis **Outils de développement → Actions**, les scripts et les automatisations.

Dans toutes les actions, l'UUID est attendu au format **logs/Jeedom** (ex. `9c0300`), et non au format étiquette.

| Action | Rôle |
|--------|------|
| [`send_command`](#send_command) | Envoyer une commande brute à un module |
| [`start_learn`](#start_learn) | Activer le mode apprentissage |
| [`add_device`](#add_device) | Ajouter un module sans passer par l'interface |
| [`remove_device`](#remove_device) | Supprimer un module |
| [`bind_device`](#bind_device) | Envoyer la trame d'association |
| [`test_send`](#test_send) | Envoyer une commande et obtenir la trace de l'émission (diagnostic) |

## `send_command`

Envoie une commande à un module déjà enregistré. Dans la plupart des cas, les actions standard des entités (`light.turn_on`, `cover.open_cover`…) suffisent.

| Champ | Requis | Description |
|-------|--------|-------------|
| `uuid` | Oui | UUID du module |
| `ac` | Oui | `on`, `off`, `toggle`, `up`, `down`, `stop`, `goto`, `groups`, `customerScenes` ou `schneiderScenes` |
| `options` | Non | Nombre de 0 à 100 |

```yaml
action: odace_sfsp.send_command
data:
  uuid: "472500"
  ac: "toggle"
```

Pour `goto`, `options` est un **pourcentage de fermeture** : 0 ouvre complètement, 100 ferme complètement. C'est l'inverse de la position Home Assistant.

```yaml
# Volet fermé aux trois quarts
action: odace_sfsp.send_command
data:
  uuid: "9c0300"
  ac: "goto"
  options: 75
```

## `start_learn`

Active le mode apprentissage. Le premier module qui se signale est enregistré avec un nom automatique et, s'il est commandable, associé dans la foulée.

| Champ | Requis | Description |
|-------|--------|-------------|
| `timeout` | Non | Durée en secondes, de 5 à 300. 60 par défaut. |

```yaml
action: odace_sfsp.start_learn
data:
  timeout: 120
```

Si un module s'est signalé dans les 60 secondes précédant l'appel, il est enregistré immédiatement, sans nouvel appui.

## `add_device`

Ajoute un module à partir de ses caractéristiques.

| Champ | Requis | Description |
|-------|--------|-------------|
| `uuid` | Oui | UUID du module : 6 caractères hexadécimaux, 8 pour une scène |
| `model` | Oui | `dcl`, `switch`, `shutter`, `generic`, `plug` ou `scene` |
| `name` | Oui | Nom de l'appareil |
| `mac` | Non | Adresse MAC BLE du module |

```yaml
action: odace_sfsp.add_device
data:
  uuid: "472500"
  model: "dcl"
  name: "Plafonnier du salon"
```

Cette action n'envoie pas la trame d'association. Pour un module commandable neuf, enchaîner avec `bind_device`.

## `remove_device`

Supprime un module, son appareil et son entité. Le module n'est pas désappairé : pour cela, passer par [l'interface](Gestion-des-modules#supprimer-un-module).

| Champ | Requis | Description |
|-------|--------|-------------|
| `uuid` | Oui | UUID du module |

```yaml
action: odace_sfsp.remove_device
data:
  uuid: "472500"
```

## `bind_device`

Envoie la trame d'association à un module commandable (`dcl`, `shutter`, `plug`, `generic`) déjà enregistré. Le module doit être en mode apprentissage : appuyer sur son bouton juste avant.

À utiliser après un ajout manuel, ou si l'association a été perdue. Sans objet pour les interrupteurs.

| Champ | Requis | Description |
|-------|--------|-------------|
| `uuid` | Oui | UUID du module |

```yaml
action: odace_sfsp.bind_device
data:
  uuid: "472500"
```

Si la trame ne peut pas être émise, l'action se termine en erreur.

## `test_send`

Action de diagnostic, réservée au mode contrôleur Bluetooth local. Elle envoie une commande à un module et retourne la trace de ce que l'adaptateur a réellement émis. Elle ne modifie pas l'état de l'entité : c'est la réponse du module qui le met à jour.

| Champ | Requis | Description |
|-------|--------|-------------|
| `uuid` | Oui | UUID du module |
| `ac` | Non | Commande : `on` (par défaut), `off`, `toggle`, `up`, `down`, `stop` |
| `method` | Non | `hcitool` ou `mgmt` (Noyau Linux). Par défaut, la [méthode configurée](Parametres-avances#méthode-démission) |
| `duration` | Non | Durée de diffusion en secondes, 0,5 par défaut (méthode `mgmt`) |
| `interval_ms` | Non | Intervalle d'émission en millisecondes, 100 par défaut (méthode `mgmt`) |

Dans **Outils de développement → Actions**, cocher **Renvoyer la réponse** pour lire le compte rendu.

```yaml
action: odace_sfsp.test_send
data:
  uuid: "472500"
  ac: "on"
  method: mgmt
```

Le compte rendu contient notamment :

| Champ | Contenu |
|-------|---------|
| `success` | La trame a-t-elle été émise |
| `steps` | Résultat de chaque étape (méthode `mgmt`) |
| `controller` | Adresse de l'adaptateur et état d'alimentation (méthode `mgmt`) |
| `hci_trace` | Commandes réellement passées à l'adaptateur : données émises, type d'annonce, type d'adresse, intervalle |

`method` ne fait que choisir le moyen d'émission de cet essai, sans repli. Le réglage de l'intégration n'est pas modifié. C'est le compte rendu à joindre à une [issue](https://github.com/slemeur91/odace_sfsp/issues) sur un problème d'émission.
