# Types de modules et entités

Chaque module associé devient un **appareil** Home Assistant (fabricant Schneider Electric), rattaché à la passerelle Odace SFSP, avec une entité dont le domaine dépend du type choisi.

| Type | Domaine | Commandable | Association | Fonctions |
|------|---------|-------------|-------------|-----------|
| `switch` | `event` | Non | Non | Événement à chaque appui |
| `dcl` | `light` | Oui | Oui | Allumer, éteindre |
| `generic` | `switch` | Oui | Oui | Allumer, éteindre |
| `plug` | `switch` (prise) | Oui | Oui | Allumer, éteindre |
| `shutter` | `cover` (volet) | Oui | Oui | Ouvrir, fermer, arrêter, positionner |
| `scene` | `scene` | Oui | Non | Activer |

## `switch` : interrupteur sans fil

L'interrupteur Odace ne se commande pas : il émet une trame à chaque appui. Il est représenté par une entité **événement**, à utiliser comme déclencheur d'automatisation.

Types d'événement possibles :

| Événement | Signification |
|-----------|---------------|
| `off`, `on`, `toggle` | Extinction, allumage, bascule |
| `dim_up`, `dim_down` | Variation montante, descendante |
| `up`, `down`, `stop` | Montée, descente, arrêt |
| `scene_user`, `scene_in`, `scene_out` | Scène utilisateur, scène d'arrivée, scène de départ |

Chaque événement porte les attributs `label` (libellé) et `firmware` (version du module).

Le type émis dépend du modèle d'interrupteur et de sa configuration. Pour le connaître, appuyer sur l'interrupteur et lire l'attribut `event_type` de l'entité dans **Outils de développement → États**.

Exemples d'utilisation : [Automatisations](Automatisations).

## `dcl` : éclairage

Entité `light` en tout ou rien, sans variation. L'état est mis à jour à chaque trame du module : un allumage par un interrupteur associé directement au DCL est donc visible dans Home Assistant.

## `generic` et `plug`

Entités `switch` au comportement identique. Seule la classe change : commutateur pour `generic`, prise pour `plug`.

## `shutter` : volet roulant

Entité `cover` de classe volet. La position suit la convention Home Assistant : 0 % fermé, 100 % ouvert.

- Pendant le mouvement, le module remonte sa position et l'entité affiche « ouverture » ou « fermeture ».
- Un volet non calibré ne remonte pas de position : seuls les états ouvert et fermé sont alors connus. La calibration se fait sur le module, voir sa notice.

## `scene` : scène

Entité `scene`. L'activer envoie la commande de scène aux modules concernés.

Une scène n'est pas un module physique : c'est un identifiant de **8 caractères hexadécimaux** mémorisé par les modules, de type « personnalisée » ou « Schneider ».

### Retrouver les scènes (depuis la version 2.1.1)

1. **Configurer → Rechercher les scènes d'un module**.
2. Choisir un module `dcl`, `shutter` ou `generic` déjà enregistré, et le type de scènes à rechercher.
3. Home Assistant interroge le module, qui répond avec les scènes qu'il connaît (trois au plus par type). Une entité est créée pour chaque scène nouvelle.

<img src="images/rechercher-scenes.png" alt="Rechercher les scènes d'un module" width="480">

L'écran suivant affiche les scènes annoncées par le module et le nombre de scènes créées. C'est la méthode du plugin Jeedom. Une scène peut aussi être ajoutée à la main avec son identifiant de 8 caractères ; son type se règle ensuite dans **Modifier un module**.

Ce type n'a pas été testé sur du matériel réel. Jusqu'à la version 2.1.0, les scènes ne pouvaient pas être envoyées : leur identifiant était limité à 6 caractères.

## Comportement des états

- **Mise à jour immédiate** : après une commande, l'entité prend tout de suite le nouvel état, que la trame du module vient ensuite confirmer.
- **Après un redémarrage** : depuis la version 2.1.1, les lumières, commutateurs et volets reprennent leur dernier état connu, que la première trame du module vient ensuite confirmer.
- **Commande non émise** : depuis la version 2.1.1, une commande qui n'a pas pu partir affiche une erreur. Une commande émise mais non reçue par le module n'est pas détectée ; la prochaine annonce du module corrige l'état affiché. Voir [Dépannage et FAQ](Depannage-et-FAQ).

## Choisir le bon type

Le type est détecté automatiquement lors de l'association. Il peut être corrigé ensuite : voir [Modifier un module](Gestion-des-modules#modifier-un-module).
