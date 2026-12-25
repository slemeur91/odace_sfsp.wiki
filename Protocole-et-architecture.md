# Protocole et architecture

Cette page s'adresse aux contributeurs. Elle décrit le protocole tel qu'il est implémenté dans le code, lui-même porté du plugin Jeedom `beagle`. Ce n'est pas une spécification officielle de Schneider Electric.

## Principe

Les modules Odace SFSP communiquent par **annonces Bluetooth Low Energy non connectables**. Il n'y a ni connexion ni accusé de réception : chaque acteur diffuse une trame de 31 octets, et les autres l'écoutent.

- Un module diffuse son état, ou une demande d'association quand on appuie sur son bouton.
- Le contrôleur diffuse une commande, signée pour que seuls ses modules l'acceptent.

Les trames sont notées ci-dessous en hexadécimal, soit 62 caractères. Les positions sont des indices de caractères, à partir de 0.

## Trame émise par le contrôleur

### En-tête commun

| Position | Valeur | Rôle |
|----------|--------|------|
| 0–5 | `020104` | Drapeaux de l'annonce BLE |
| 6–9 | `1BFF` | Longueur et type « données fabricant » |
| 10–13 | `B602` | Identifiant fabricant Schneider Electric (`0x02B6`) |
| 14–17 | `A244` | Type d'émetteur : passerelle |
| 18–21 | `0101` | Version et format |

### Trame de commande

| Position | Longueur | Contenu |
|----------|----------|---------|
| 22–23 | 2 | `A0` : commande |
| 24–29 | 6 | UUID du contrôleur, constant |
| 30–31 | 2 | `01` |
| 32–33 | 2 | Code d'action |
| 34–35 | 2 | Famille du module ciblé |
| 36–43 | 8 | Cible : `FF` + UUID du module (UUID + `FF` pour un volet) |
| 44–45 | 2 | Paramètre : `FF` par défaut, ou la valeur de `options` |
| 46–49 | 4 | `FFFF` |
| 50–53 | 4 | Compteur aléatoire |
| 54–61 | 8 | Signature |

Codes d'action :

| Action | Code | Action | Code |
|--------|------|--------|------|
| `off` | `00` | `stop` | `07` |
| `on` | `01` | `groups` | `0B` |
| `toggle` | `02` | `customerScenes` | `0C` |
| `up` | `05` | `schneiderScenes` | `0D` |
| `down` | `06` | `goto` | `20` |

Familles ciblées : `0F` interrupteur, `1F` DCL, `2F` générique, `3F` volet, `4F` prise, `FF` scène.

Pour une scène, le paramètre vaut `FC` (personnalisée) ou `FD` (Schneider).

### Trame d'association

| Position | Longueur | Contenu |
|----------|----------|---------|
| 22–23 | 2 | `A1` : association |
| 24–29 | 6 | UUID du contrôleur |
| 30–53 | 24 | Clé Jeedom |
| 54–61 | 8 | Signature |

La clé Jeedom fait donc 12 octets, soit 24 caractères hexadécimaux.

La même trame sert à associer et à désappairer : elle fait basculer l'état d'association du module.

### Signature

La signature est un **AES-CMAC** tronqué à ses 4 premiers octets.

- **Données signées** : l'adresse MAC du contrôleur, octets inversés, suivie de la trame à partir de la position 22, dans laquelle l'octet en position 30–31 est remplacé par `FF`.
- **Clé d'une trame de commande** : `A1` + UUID du contrôleur + clé Jeedom, soit 16 octets.
- **Clé d'une trame d'association** : une clé fixe commune à tous les modules, définie dans `const.py`.

C'est ce qui explique le comportement de l'intégration : un module retient la clé reçue à l'association, puis n'accepte que les commandes signées avec cette clé et cette adresse MAC.

## Trame émise par un module

| Position | Contenu |
|----------|---------|
| 0–13 | En-tête BLE et identifiant fabricant (`0201041bffb602` ou `0201061bffb602`) |
| 14–17 | Type de module |
| 22–23 | Fonction de la trame |
| 24–29 | UUID du module |
| 30–31 | Octet de répétition |
| 32–33 | Code d'état ou d'action |

Types de module et fonctions :

| Module | Type | État | Association | Groupes | Scènes |
|--------|------|------|-------------|---------|--------|
| Interrupteur | `8e44` | `00` | `01` | | |
| DCL | `9844` | `10` | `11` | `1b` | `1c`, `1d` |
| Générique | `9244` | `20` | `21` | | |
| Volet | `8f44` | `30` | `31` | `3b` | `3c`, `3d` |
| Prise | `9044` | `40` | `41` | | |

Les trames de type `a244` sont celles du contrôleur lui-même, captées en retour : elles sont ignorées.

Codes en position 32–33 :

| Code | Interrupteur | DCL, générique, prise | Volet |
|------|--------------|-----------------------|-------|
| `00` | `off` | Éteint | Ouvert |
| `01` | `on` | Allumé | Fermé |
| `02` | `toggle` | | |
| `03`, `04` | Variation +, − | | |
| `05`, `06`, `07` | Montée, descente, arrêt | | Ouverture, fermeture, arrêté |
| `08`, `09`, `0a` | Scène utilisateur, arrivée, départ | | |
| `10` | | Association refusée | Association refusée |
| `11` | | Association acceptée | Association acceptée |
| `12` | | Associé | Associé |
| `13` | | Désappairé | Désappairé |

Pour un volet en mouvement ou arrêté, la position se lit en 44–45 comme un pourcentage de fermeture. La valeur `FF` signale une position inconnue.

Les modules commandables indiquent aussi deux groupes à partir de la position 36, et leur version de firmware en fin de trame.

### Déduplication

Un module répète plusieurs fois la même trame. Le parseur écarte :

- une trame identique à la précédente du même module, octet de répétition mis à part ;
- pour les modules autres que les interrupteurs, une trame qui porte les mêmes données que la précédente.

Les trames d'association ne sont jamais écartées.

## Organisation du code

Tout se trouve dans `custom_components/odace_sfsp/`.

| Fichier | Rôle |
|---------|------|
| `__init__.py` | Mise en place de l'entrée, appareil passerelle, enregistrement des services |
| `config_flow.py` | Ajout du contrôleur et menu **Configurer** |
| `coordinator.py` | Écoute des trames, liste des modules, apprentissage, scènes, envoi des commandes |
| `pairing.py` | Association et désappairage |
| `adapter.py` | Contrôleur Bluetooth local : choix de l'interface, rallumage, nouvel essai |
| `parser.py` | Décodage des trames reçues |
| `sender.py` | Construction, signature et émission des trames |
| `mgmt.py` | Émission par le canal de gestion du noyau, état du contrôleur, trace HCI de diagnostic |
| `const.py` | Constantes du protocole |
| `entity.py` | Base commune des entités |
| `light.py`, `switch.py`, `cover.py`, `event.py`, `scene.py` | Entités, une plateforme par domaine |
| `services.yaml`, `strings.json`, `translations/` | Description des services et textes de l'interface |

### Tests

Les tests du dossier `tests/` se lancent sans Home Assistant ni matériel, avec Python 3.13 ou plus récent :

```bash
pip install pytest cryptography voluptuous
```

```bash
pytest tests
```

Home Assistant, `hcitool` et `hciconfig` y sont simulés. Un essai sur un vrai module reste nécessaire avant de publier une version.

### Réception

```mermaid
flowchart LR
    M[Module Odace] -- annonce BLE --> B[Intégration Bluetooth de HA]
    B -- identifiant fabricant 0x02B6 --> C[coordinator]
    C --> P[parser]
    P --> C
    C -- signal par UUID --> E[Entité]
```

Le coordinateur s'abonne en écoute passive aux annonces de l'identifiant fabricant Schneider. Une trame décodée est transmise à l'entité concernée par un signal propre à son UUID.

Une trame d'association suit un autre chemin :

- module inconnu, mode apprentissage actif : le module est enregistré ;
- module inconnu, mode apprentissage inactif : la demande est mémorisée 60 secondes, pour l'écran d'ajout ;
- module connu en attente de désappairage : la trame de désappairage est envoyée ;
- module commandable connu et « à associer » (ajouté ou marqué à réassocier depuis moins de 30 minutes) : la trame d'association est envoyée, avec un délai minimal de 5 secondes entre deux envois. La marque est enregistrée dans l'entrée de configuration et survit à un redémarrage ;
- module commandable connu et déjà associé : la trame est ignorée. La trame d'association étant une bascule, la renvoyer désassocierait le module.

Un module ajouté depuis la liste des modules détectés reçoit la trame d'association environ une seconde après l'ajout, sans attendre un nouvel appui. C'est le comportement du plugin Jeedom.

### Émission

```mermaid
flowchart LR
    E[Entité ou service] --> C[coordinator]
    C --> S[sender : trame + signature]
    S --> H[hcitool sur l'adaptateur local]
    S --> K[Noyau Linux, canal de gestion]
    S --> A[Service ESPHome sur l'ESP32]
    H --> M[Module Odace]
    K --> M
    A --> M
```

- **Adaptateur local, méthode `hcitool`** (par défaut) : la trame est diffusée 0,5 seconde par des commandes HCI, en mode étendu d'abord, puis en mode historique si le contrôleur le refuse. L'écoute est coupée pendant l'émission.
- **Adaptateur local, méthode Noyau Linux** (expérimentale) : la trame est confiée au noyau par son canal de gestion, avec un intervalle de 100 ms, puis retirée après 0,5 seconde. Le noyau lui fixe aussi une durée de vie de 3 secondes, pour qu'elle disparaisse même si Home Assistant s'arrête. En cas d'échec, la commande est rejouée par `hcitool`. Les trames d'association passent toujours par `hcitool` (voir ci-dessous).
- **ESP32** : le service ESPHome est appelé toutes les 100 ms pendant 0,5 seconde.

Dans les deux méthodes locales, un verrou par interface empêche deux émissions de se chevaucher.

#### Ce que les modules exigent de la trame

Des essais sur un module `dcl` (octobre 2026) ont établi que :

- les flags `02 01 04` doivent être **en tête** de la trame, avant les données fabricant. Une trame aux mêmes octets mais avec les flags à la fin est ignorée ;
- pour une **commande**, le type d'annonce (connectable ou non) et l'adresse d'émission (réelle ou aléatoire) sont indifférents.

Pour une **trame d'association** en revanche, un module n'a pas répondu à une trame émise par le noyau, donc avec une adresse aléatoire, alors que la même trame émise par `hcitool`, avec l'adresse réelle de l'adaptateur, l'a associé aussitôt (novembre 2026). L'intégration émet donc les trames d'association par `hcitool` quelle que soit la méthode choisie.

C'est pourquoi l'API D-Bus de BlueZ (`LEAdvertisingManager1`) ne peut pas servir : elle place toujours les données fabricant avant les flags. Le canal de gestion du noyau, lui, accepte les 31 octets tels quels.

### Persistance

La liste des modules, la clé et la MAC sont stockées dans les données de l'entrée de configuration. Un ajout ou une modification de module ne recharge pas l'intégration : les plateformes sont averties par un signal et créent les entités manquantes. Seul un changement de contrôleur, de clé ou de MAC déclenche un rechargement.

## Contribuer

Les types `shutter`, `plug` et `scene` n'ont pas été testés sur du matériel réel. Les retours sont les bienvenus, accompagnés de logs de débogage : ouvrir une [issue](https://github.com/slemeur91/odace_sfsp/issues) ou une pull request sur le [dépôt](https://github.com/slemeur91/odace_sfsp).
