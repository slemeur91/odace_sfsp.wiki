# Gestion des modules

Tout se passe dans **Paramètres → Appareils et services → Schneider Odace SFSP → Configurer**.

<img src="images/menu-configuration.png" alt="Menu Configurer" width="480">

| Action | Rôle |
|--------|------|
| Ajouter un module | Associer un nouveau module |
| Modifier un module | Changer le nom, le type, l'UUID ou la MAC |
| Supprimer un module | Retirer un module, avec ou sans désappairage |
| Modifier le contrôleur Bluetooth | Voir [Contrôleur Bluetooth](Controleur-Bluetooth#changer-de-contrôleur) |
| Paramètres avancés | Voir [Paramètres avancés](Parametres-avances) |

## Ajouter un module

1. **Appuyer une fois sur le bouton du module.** Il passe en mode apprentissage pendant 60 secondes et clignote rouge et vert.
2. Dans la minute, ouvrir **Configurer → Ajouter un module**. Le module apparaît dans la liste **Module BLE détecté**, avec son UUID et son type.
3. Saisir un nom, vérifier le type, puis valider.

<img src="images/menu-ajout-module.png" alt="Ajout d'un module" width="480">

L'entité est créée immédiatement. Pour les modules commandables (`dcl`, `generic`, `shutter`, `plug`), la trame d'association est envoyée automatiquement tant que le module clignote encore.

Si la liste est vide, l'écran a été ouvert avant l'appui ou plus de 60 secondes après. Fermer la fenêtre, appuyer à nouveau sur le module et rouvrir.

### Champs du formulaire

| Champ | Description |
|-------|-------------|
| Module BLE détecté | Modules vus en mode apprentissage dans les 60 dernières secondes. Choisir **Saisir manuellement** pour renseigner l'UUID à la main. |
| Format de l'UUID saisi | **Logs/Jeedom** (ex. `9c0300`) ou **étiquette module** (ex. `00039c`, octets inversés, converti automatiquement). |
| UUID | 6 caractères hexadécimaux. Ignoré si un module détecté est sélectionné. |
| Nom | Laisser vide pour un nom automatique, `Odace SFSP <type> <uuid>`. |
| Modèle | `dcl`, `switch`, `shutter`, `generic`, `plug` ou `scene`. Voir [Types de modules et entités](Types-de-modules-et-entites). |
| Adresse MAC BLE du module | Optionnelle. Complétée automatiquement à la première trame reçue. |

### Saisie manuelle

Un module peut être ajouté sans passer par le mode apprentissage, à partir de l'UUID imprimé sur son étiquette (format **étiquette module**). Un module commandable ajouté ainsi n'est pas encore associé : voir ci-dessous.

Pour ajouter beaucoup de modules d'un coup, utiliser l'[import](Parametres-avances#export-et-import-des-modules).

### Réassocier un module

Un module commandable connu de l'intégration se réassocie de deux façons :

- **Appuyer sur son bouton** : dès que le module repasse en mode apprentissage, l'intégration lui renvoie la trame d'association. C'est aussi ce qui se produit après une réinitialisation du module.
- **Appeler l'action** [`odace_sfsp.bind_device`](Services#bind_device) avec son UUID, pendant que le module est en mode apprentissage.

Les interrupteurs (`switch`) ne s'associent pas : ils ne font qu'émettre.

## Modifier un module

Choisir le module, puis modifier ses champs.

<p>
  <img src="images/menu-modification-module-1.png" alt="Modification d'un module, étape 1" width="49%" align="top">
  <img src="images/menu-modification-module-2.png" alt="Modification d'un module, étape 2" width="49%" align="top">
</p>

- **Nom ou MAC seuls** : l'appareil est simplement mis à jour. Un changement de nom recharge l'intégration pour renommer aussi l'entité.
- **Type ou UUID** : l'appareil et son entité sont supprimés, puis recréés. Aucune entité orpheline ne subsiste, mais l'identifiant d'entité et les automatisations qui s'y réfèrent sont à vérifier. Un changement de type recharge l'intégration.

L'écran rappelle l'UUID actuel et son équivalent au format étiquette.

## Supprimer un module

Choisir le module, puis le mode de suppression.

<p>
  <img src="images/menu-suppression-module-1.png" alt="Suppression d'un module, étape 1" width="49%" align="top">
  <img src="images/menu-suppression-module-2.png" alt="Suppression d'un module, étape 2" width="49%" align="top">
</p>

| Option | Effet |
|--------|-------|
| Supprimer de HA uniquement | Retire l'appareil et son entité. Le module reste associé au contrôleur. |
| Désappairer le module puis supprimer de HA | Rompt aussi l'association côté module. |

### Déroulement du désappairage

1. Valider l'option, puis **appuyer sur le bouton physique du module dans les 60 secondes**.
2. L'intégration envoie la trame de désappairage.
3. Le module confirme, et l'appareil est supprimé de Home Assistant.

Sans confirmation du module dans les 15 secondes qui suivent l'envoi, la suppression est forcée. Sans appui dans les 60 secondes, le désappairage est annulé et le module reste en place.

Si le bouton n'est pas accessible, faire une réinitialisation longue du module (10 secondes), puis le supprimer avec l'option **Supprimer de HA uniquement**.
