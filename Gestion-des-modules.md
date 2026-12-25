# Gestion des modules

Tout se passe dans **Paramètres → Appareils et services → Schneider Odace SFSP → Configurer**.

<img src="images/menu-configuration.png" alt="Menu Configurer" width="480">

| Action | Rôle |
|--------|------|
| Ajouter un module | Associer un nouveau module |
| Modifier un module | Changer le nom, le type, l'UUID ou la MAC |
| Supprimer un module | Retirer un module, avec ou sans désappairage |
| Réassocier un module | Renvoyer la trame d'association à un module qui n'obéit plus, voir [Réassocier un module](#réassocier-un-module) |
| Rechercher les scènes d'un module | Créer les scènes mémorisées par un module, voir [Types de modules et entités](Types-de-modules-et-entites#scene--scène) |
| Modifier le contrôleur Bluetooth | Voir [Contrôleur Bluetooth](Controleur-Bluetooth#changer-de-contrôleur) |
| Paramètres avancés | Voir [Paramètres avancés](Parametres-avances) |

## Ajouter un module

1. **Appuyer une fois sur le bouton du module.** Il passe en mode apprentissage pendant 60 secondes et clignote rouge et vert.
2. Dans la minute, ouvrir **Configurer → Ajouter un module**. Le module apparaît dans la liste **Module BLE détecté**, avec son UUID et son type.
3. Saisir un nom, vérifier le type, puis valider.

<img src="images/menu-ajout-module.png" alt="Ajout d'un module" width="480">

L'entité est créée immédiatement. Pour les modules commandables (`dcl`, `generic`, `shutter`, `plug`) choisis dans la liste des modules détectés, la trame d'association est envoyée environ une seconde après la validation, comme avec Jeedom. Le type du module est alors repris de sa trame, même si le champ **Modèle** indique autre chose. Si le module a cessé de clignoter, appuyer à nouveau sur son bouton dans les 30 minutes : la trame part à l'appui, voir [Réassocier un module](#réassocier-un-module).

### Suivre l'association dans les journaux

Chaque étape est écrite dans les journaux de Home Assistant, sans activer le mode débogage :

| Message | Signification |
|---------|---------------|
| `Association de <uuid> : module en mode association → envoi immédiat de la trame d'association` | Module ajouté depuis la liste des modules détectés |
| `Association de <uuid> : en attente d'un appui sur le bouton du module (30 min)` | Module ajouté manuellement, ou à réassocier |
| `Association de <uuid> : appui sur le bouton reçu → envoi de la trame d'association` | Le module « à associer » s'est signalé |
| `Association de <uuid> : trame d'association envoyée […]` | Trame émise, réponse attendue |
| `Association de <uuid> : réussie, le module a répondu « associé »` | Terminé |
| `Association de <uuid> : aucune réponse du module après 5 s…` (avertissement) | Vérifier que le module clignote, puis appuyer à nouveau sur son bouton |
| `Association de <uuid> : appui sur le bouton reçu mais module déjà associé, rien n'est envoyé` | Module déjà associé : utiliser **Réassocier un module** s'il n'obéit pas |

En cas de problème, ces lignes suffisent à savoir à quelle étape l'association s'arrête.

Si la liste est vide, l'écran a été ouvert avant l'appui ou plus de 60 secondes après. Fermer la fenêtre, appuyer à nouveau sur le module et rouvrir.

### Champs du formulaire

| Champ | Description |
|-------|-------------|
| Module BLE détecté | Modules vus en mode apprentissage dans les 60 dernières secondes. Choisir **Saisir manuellement** pour renseigner l'UUID à la main. |
| Format de l'UUID saisi | **Logs/Jeedom** (ex. `9c0300`) ou **étiquette module** (ex. `00039c`, octets inversés, converti automatiquement). |
| UUID | 6 caractères hexadécimaux. Ignoré si un module détecté est sélectionné. |
| Nom | Laisser vide pour un nom automatique, `Odace SFSP <type> <uuid>`. |
| Modèle | `dcl`, `switch`, `shutter`, `generic`, `plug` ou `scene`. Ignoré si un module détecté est sélectionné : son type est connu par sa trame. Voir [Types de modules et entités](Types-de-modules-et-entites). |
| Adresse MAC BLE du module | Optionnelle. Complétée automatiquement à la première trame reçue. |

### Saisie manuelle

Un module peut être ajouté sans passer par le mode apprentissage, à partir de l'UUID imprimé sur son étiquette (format **étiquette module**). Un module commandable ajouté ainsi n'est pas encore associé : voir ci-dessous.

Pour ajouter beaucoup de modules d'un coup, utiliser l'[import](Parametres-avances#export-et-import-des-modules).

### Réassocier un module

La trame d'association est une **bascule** : elle associe un module libre, mais désassocie un module déjà associé. Depuis la version 2.1.1, l'intégration ne l'envoie donc plus à chaque appui sur le bouton d'un module connu, mais seulement à un module « à associer ».

Un module est « à associer » pendant 30 minutes, y compris si Home Assistant redémarre entre-temps (depuis la version 2.2.1) :

- après son ajout par **Ajouter un module** ;
- après **Configurer → Réassocier un module**, à utiliser pour un module réinitialisé ou qui n'obéit plus.

Pendant ce délai, un appui sur le bouton du module déclenche l'envoi de la trame. Dès que le module répond « associé », il n'est plus « à associer » : un appui ultérieur, par exemple pour lui associer un interrupteur sans fil, ne touche plus à son association avec Home Assistant.

Si le module était encore associé (supprimé de Home Assistant sans désappairage, puis rajouté), la trame le désassocie. Une alerte « Module Odace … désassocié » apparaît dans **Paramètres → Réparations** : appuyer une seconde fois sur son bouton le réassocie et lève l'alerte.

<img src="images/reassocier-module.png" alt="Réassocier un module" width="480">

L'action [`odace_sfsp.bind_device`](Services#bind_device) envoie toujours la trame immédiatement, pendant que le module est en mode apprentissage.

Avec la méthode d'émission **Noyau Linux**, les trames d'association partent quand même par `hcitool` : voir [Paramètres avancés](Parametres-avances#méthode-démission).

Les interrupteurs (`switch`) ne s'associent pas : ils ne font qu'émettre.

## Modifier un module

Choisir le module, puis modifier ses champs.

<p>
  <img src="images/menu-modification-module-1.png" alt="Modification d'un module, étape 1" width="49%" align="top">
  <img src="images/menu-modification-module-2.png" alt="Modification d'un module, étape 2" width="49%" align="top">
</p>

- **Nom ou MAC seuls** : l'appareil est simplement mis à jour. Un changement de nom recharge l'intégration pour renommer aussi l'entité.
- **Type ou UUID** : l'appareil et son entité sont supprimés, puis recréés. Aucune entité orpheline ne subsiste, mais l'identifiant d'entité et les automatisations qui s'y réfèrent sont à vérifier. Un changement de type recharge l'intégration.

L'écran rappelle l'UUID actuel et son équivalent au format étiquette. Un UUID déjà utilisé par un autre module est refusé.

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

1. Valider l'option. Un écran d'attente s'affiche : **appuyer une fois sur le bouton physique du module dans les 60 secondes**.
2. L'intégration envoie une seule trame de désappairage et attend la réponse du module, 15 secondes au plus.
3. L'écran affiche le résultat.

| Résultat | Conséquence |
|----------|-------------|
| Le module confirme le désappairage | L'appareil est supprimé de Home Assistant |
| Le module répond « associé » | Il n'était pas associé et vient de l'être : il est conservé. Relancer le désappairage et appuyer de nouveau |
| Pas de réponse du module | Le module est conservé. Rapprocher le contrôleur ou réessayer |
| Pas d'appui dans les 60 secondes, ou fenêtre fermée avant l'appui | Le désappairage est annulé, le module est conservé |

Le module n'est jamais supprimé sans confirmation de sa part. Le désappairage n'est proposé que pour les modules commandables (`dcl`, `shutter`, `plug`, `generic`).

Si le bouton n'est pas accessible, faire une réinitialisation longue du module (10 secondes), puis le supprimer avec l'option **Supprimer de HA uniquement**.
