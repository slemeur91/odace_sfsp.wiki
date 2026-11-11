# Installation

## Prérequis

| Élément | Exigence |
|---------|----------|
| Home Assistant | 2026.4.0 ou plus récent |
| HACS (installation via HACS) | 2.0.0 ou plus récent |
| Intégration **Bluetooth** de Home Assistant | Active : elle assure la réception des trames des modules |
| Contrôleur Bluetooth | Un adaptateur local (intégré ou USB) **ou** un ESP32 sous ESPHome |

L'intégration ne demande aucune dépendance Python supplémentaire.

En mode adaptateur local, l'envoi des commandes passe par l'outil `hcitool` de BlueZ, qui doit donc être disponible sur la machine qui héberge Home Assistant. La méthode d'émission expérimentale **Noyau Linux**, disponible depuis la version 2.2.0, s'en passe pour les commandes, mais `hcitool` reste nécessaire pour associer les modules : voir [Paramètres avancés](Parametres-avances#méthode-démission).

## Installation via HACS

[![Ouvrir le dépôt dans HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=slemeur91&repository=odace_sfsp&category=integration)

1. Cliquer sur le bouton ci-dessus, ou ajouter `https://github.com/slemeur91/odace_sfsp` comme dépôt personnalisé de type **Intégration** dans HACS.
2. Télécharger **Schneider Odace SFSP**.
3. Redémarrer Home Assistant.

## Installation manuelle

1. Copier le dossier `custom_components/odace_sfsp/` dans `<config>/custom_components/`.
2. Redémarrer Home Assistant.

## Ajouter l'intégration

1. Aller dans **Paramètres → Appareils et services → Ajouter une intégration**.
2. Chercher **Schneider Odace SFSP**.
3. Choisir le contrôleur Bluetooth : voir [Contrôleur Bluetooth](Controleur-Bluetooth).

Une fois le contrôleur ajouté, passer à la [gestion des modules](Gestion-des-modules).

## Mise à jour

Via HACS, la mise à jour est proposée comme pour toute intégration. En installation manuelle, remplacer le dossier `custom_components/odace_sfsp/` par la nouvelle version. Dans les deux cas, redémarrer Home Assistant.

Les modules associés et la clé sont conservés. Par précaution, vous pouvez [exporter la liste des modules](Parametres-avances#export-et-import-des-modules) avant une mise à jour.
