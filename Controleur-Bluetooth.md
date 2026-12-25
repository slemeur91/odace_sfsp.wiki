# Contrôleur Bluetooth

Le contrôleur Bluetooth est l'émetteur qui envoie les commandes aux modules Odace. Son adresse MAC entre dans la signature de chaque trame : les modules n'obéissent qu'au contrôleur avec lequel ils ont été associés.

La réception des trames des modules passe, elle, par l'intégration **Bluetooth** de Home Assistant, quel que soit le mode choisi.

## Choisir le mode

Au premier ajout de l'intégration, deux modes sont proposés :

<img src="images/menu-ajout-controleur.png" alt="Choix du contrôleur Bluetooth" width="480">

| | Contrôleur local (HCI) | ESP32 (ESPHome) |
|---|---|---|
| Matériel | Bluetooth intégré ou clé USB sur la machine Home Assistant | ESP32 flashé avec ESPHome |
| Cas d'usage | Home Assistant proche des modules | Modules éloignés du serveur, ou serveur sans Bluetooth |
| Préparation | Aucune | Firmware à adapter : voir [Configuration ESPHome](Configuration-ESPHome) |
| Machine virtuelle | La clé USB doit être passée à la VM (Proxmox, par exemple) | Rien à passer à la VM |

Le mode local est le plus simple à mettre en place. Le mode ESPHome permet de placer l'émetteur au plus près des modules.

## Mode local (HCI)

L'intégration liste les adaptateurs détectés avec leur adresse MAC, typiquement `hci0`, et présélectionne le premier adaptateur réel. Choisir l'adaptateur et valider. Une interface fantôme, d'adresse `00:00:00:00:00:00`, est refusée : elle n'émet rien et signerait les trames avec une MAC nulle.

<p>
  <img src="images/ajout-controleur-hci-1.png" alt="Ajout d'un contrôleur HCI, étape 1" width="49%" align="top">
  <img src="images/ajout-controleur-hci-2.png" alt="Ajout d'un contrôleur HCI, étape 2" width="49%" align="top">
</p>

À la création :

- l'adresse MAC de l'adaptateur est lue automatiquement ;
- une clé d'association aléatoire est générée (la « clé Jeedom ») ;
- l'entrée prend le nom `Odace SFSP (hci0)`.

### Interface `hci` qui change au redémarrage

Sous Linux, un adaptateur peut être renuméroté (`hci0` devient `hci1`) après un redémarrage ou un rebranchement USB, parfois en laissant une interface fantôme d'adresse `00:00:00:00:00:00`. L'intégration gère ce cas sans intervention :

- au démarrage, elle vérifie que l'interface configurée répond et, depuis la version 2.2.2, qu'elle porte bien l'adresse de l'adaptateur choisi (deux adaptateurs réels peuvent être intervertis) ;
- sinon, elle bascule sur une interface opérationnelle, en priorité celle de l'adaptateur physique choisi (reconnu par sa propre adresse MAC, même si une autre adresse a été saisie dans les Paramètres avancés), et met la configuration à jour ;
- si aucune interface ne répond, elle rallume un adaptateur réel éteint, celui déjà connu en priorité ;
- avant chaque envoi, elle vérifie que l'interface existe toujours.

Un avertissement `n'est pas opérationnelle (DOWN ou disparue) ou n'est plus l'adaptateur choisi → basculement sur hciX` apparaît alors dans les journaux.

Le noyau ne publie pas l'adresse des adaptateurs dans `/sys/class/bluetooth` : elle est lue par `hciconfig`, ou par le canal de gestion du noyau avec la méthode Noyau Linux. Jusqu'à la version 2.2.0, l'intégration la cherchait dans sysfs et ne reconnaissait donc pas son adaptateur après une renumérotation.

Si l'interface est présente mais éteinte et qu'aucune autre ne répond, l'intégration tente de la rallumer, une fois par minute au plus, puis rejoue la commande.

### Bluetooth 4 et Bluetooth 5

Les contrôleurs Bluetooth 5 refusent les commandes d'émission historiques une fois passés en mode étendu. L'intégration tente donc d'abord l'émission étendue, puis se replie sur les commandes Bluetooth 4 si le contrôleur la refuse. Aucun réglage n'est nécessaire. Si les deux sont refusées, la commande est signalée en erreur : rien n'a été émis.

### Méthode d'émission

Par défaut, l'intégration émet avec l'outil `hcitool`, comme le plugin Jeedom dont elle est issue. Depuis la version 2.2.0, une seconde méthode, **Noyau Linux**, est proposée à titre expérimental : elle n'interrompt pas l'écoute Bluetooth de Home Assistant. Les trames d'association, elles, passent toujours par `hcitool`. Elle se choisit dans les [Paramètres avancés](Parametres-avances#méthode-démission).

### Commandes simultanées

Chaque émission occupe le contrôleur environ 0,6 seconde. Les commandes sont envoyées l'une après l'autre : allumer dix lumières d'un coup prend donc quelques secondes.

## Mode ESPHome

Prérequis : l'ESP32 doit déjà être ajouté à Home Assistant par l'intégration **ESPHome**, avec un firmware qui expose le service `odace_send`. Voir [Configuration ESPHome](Configuration-ESPHome).

1. Choisir le module ESPHome dans la liste. Son adresse MAC Bluetooth est affichée pour l'identifier.
2. Choisir le service d'envoi, `odace_send` par défaut.

<p>
  <img src="images/ajout-controleur-esphome-1.png" alt="Ajout d'un contrôleur ESPHome, étape 1" width="49%" align="top">
  <img src="images/ajout-controleur-esphome-2.png" alt="Ajout d'un contrôleur ESPHome, étape 2" width="49%" align="top">
</p>

L'adresse MAC Bluetooth de l'ESP32 est détectée automatiquement. Si la liste affiche `BT: inconnue`, l'association des modules ne fonctionnera pas : relever la MAC dans les logs ESPHome, puis la saisir dans les [Paramètres avancés](Parametres-avances#clé-jeedom-et-mac-du-contrôleur).

Si aucun appareil ESPHome n'est configuré dans Home Assistant, l'ajout s'interrompt avec le message « Aucun module ESPHome trouvé ».

## Changer de contrôleur

Depuis **Paramètres → Appareils et services → Schneider Odace SFSP → Configurer**, l'entrée **Modifier le contrôleur Bluetooth** (ou **Modifier la configuration ESPHome API**) permet de sélectionner un autre adaptateur, un autre ESP32 ou un autre service. L'intégration se recharge ensuite.

Depuis la version 2.1.1, le changement **conserve l'adresse MAC enregistrée**, celle qui signe les trames : les modules déjà associés continuent d'obéir au nouveau contrôleur, sans réassociation. C'est le même mécanisme que pour la [migration depuis Jeedom](Migration-depuis-Jeedom). Seule une adresse encore vide ou égale à `00:00:00:00:00:00` est remplacée par celle du nouveau contrôleur.

Pour repartir de l'adresse du nouveau contrôleur, la saisir dans les [Paramètres avancés](Parametres-avances#clé-jeedom-et-mac-du-contrôleur), puis réassocier chaque module commandable, voir [Gestion des modules](Gestion-des-modules#réassocier-un-module).

Les interrupteurs (`switch`) ne sont pas concernés : ils émettent sans être associés au contrôleur.
