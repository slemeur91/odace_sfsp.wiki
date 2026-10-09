# Schneider Odace SFSP pour Home Assistant

Cette intégration pilote les modules **Schneider Odace SFSP** (sans fil, sans pile) depuis Home Assistant, en Bluetooth Low Energy. C'est le portage du plugin Jeedom `beagle` : le protocole, le format des trames et la clé d'association sont identiques, ce qui permet de migrer une installation Jeedom sans réassocier les modules.

Tout se configure depuis l'interface de Home Assistant, sans YAML.

## Modules supportés

| Type | Module | Entité Home Assistant | Statut | Notice |
|------|--------|-----------------------|--------|--------|
| `switch` | Interrupteur sans fil sans pile | `event` | ✅ | [Notice DCL](https://github.com/slemeur91/odace_sfsp/blob/main/hardware/notice_DCL.pdf) |
| `dcl` | Actionneur d'éclairage (DCL) | `light` | ✅ | [Notice DCL](https://github.com/slemeur91/odace_sfsp/blob/main/hardware/notice_DCL.pdf) |
| `generic` | Actionneur générique 10 A | `switch` | ✅ | [Actionneur générique 10A NLR InOut](https://github.com/slemeur91/odace_sfsp/blob/main/hardware/manuel%20SCHS520192.pdf) |
| `shutter` | Actionneur de volet roulant | `cover` | — | [Notice volet roulant](https://github.com/slemeur91/odace_sfsp/blob/main/hardware/notice_VR.pdf) · [Moteurs compatibles](https://github.com/slemeur91/odace_sfsp/blob/main/hardware/liste%20moteurs%20VR%20compatibles-Actionneur%20SE%20ma_j%209juillet2019.pdf) |
| `plug` | Actionneur faux-plafond / prise | `switch` | — | [Actionneur faux-plafond](https://github.com/slemeur91/odace_sfsp/blob/main/hardware/MFR82543-00%203mai19.pdf) |
| `scene` | Commande groupée / scène | `scene` | — | [Commandes groupées sans fil](https://github.com/slemeur91/odace_sfsp/blob/main/hardware/GDE33208-0026Sept19.pdf) |

✅ = testé et validé · — = non testé (les retours sont bienvenus)

## Par où commencer

1. [Installation](Installation) : via HACS ou manuellement.
2. [Contrôleur Bluetooth](Controleur-Bluetooth) : choisir entre un adaptateur local (HCI) et un ESP32 (ESPHome).
3. [Gestion des modules](Gestion-des-modules) : associer, modifier et supprimer les modules.

Vous venez de Jeedom ? Allez directement à [Migration depuis Jeedom](Migration-depuis-Jeedom).

## Sommaire

| Page | Contenu |
|------|---------|
| [Installation](Installation) | Prérequis, HACS, installation manuelle |
| [Contrôleur Bluetooth](Controleur-Bluetooth) | Modes HCI et ESPHome, changement de contrôleur |
| [Configuration ESPHome](Configuration-ESPHome) | Firmware de l'ESP32 et service `odace_send` |
| [Gestion des modules](Gestion-des-modules) | Association, modification, suppression, désappairage |
| [Types de modules et entités](Types-de-modules-et-entites) | Ce que chaque module crée dans Home Assistant |
| [Services](Services) | Les cinq actions `odace_sfsp.*` |
| [Automatisations](Automatisations) | Exemples prêts à adapter |
| [Migration depuis Jeedom](Migration-depuis-Jeedom) | Reprendre une installation `beagle` sans réassocier |
| [Paramètres avancés](Parametres-avances) | Clé Jeedom, MAC du contrôleur, export et import |
| [Dépannage et FAQ](Depannage-et-FAQ) | Logs, symptômes courants, signaler un problème |
| [Protocole et architecture](Protocole-et-architecture) | Format des trames et organisation du code |

## Ressources Jeedom

Ces articles décrivent l'installation physique et le comportement des modules sous Jeedom. Les principes s'appliquent tels quels à cette intégration.

- [Interrupteur Odace SFSP avec Jeedom](https://jeedomiser.fr/article/votre-interrupteur-odace-sfsp-avec-jeedom/)
- [Éclairage avec la gamme Odace SFSP et Jeedom](https://jeedomiser.fr/article/votre-eclairage-avec-la-gamme-odace-sfsp-et-jeedom/)
- [Actionneur minuteur générique Odace SFSP avec Jeedom](https://jeedomiser.fr/article/actionneur-minuteur-generique-odace-sfsp-avec-jeedom/)
- [Actionneur pour volet roulant Odace SFSP et Jeedom](https://jeedomiser.fr/article/votre-actionneur-pour-volet-roulant-odace-sfsp-et-jeedom/)
- [Interrupteur de scène Odace SFSP avec Jeedom](https://jeedomiser.fr/article/votre-interrupteur-de-scene-odace-sfsp-avec-jeedom/)
- [Tous les articles SFSP sur Jeedomiser](https://jeedomiser.fr/?s=sfsp)

## Remerciements

- **@rommess** : tests du module `generic`, de l'association des modules et des contrôleurs Bluetooth Proxmox et ESPHome.
- **@NeySlim** : contribution du support Bluetooth 5.
- **@PinPinLeLapin31** : tests du module volet, du désappairage et du problème d'interface `hci` qui change au redémarrage.
