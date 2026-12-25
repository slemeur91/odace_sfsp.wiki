# Dépannage et FAQ

## Activer les logs de débogage

Ajouter dans `configuration.yaml` :

```yaml
logger:
  default: warning
  logs:
    custom_components.odace_sfsp: debug
```

Redémarrer Home Assistant (**Paramètres → Système → Redémarrer**).

## Lire les logs

Aller dans **Paramètres → Système → Journaux** et filtrer sur `odace_sfsp`.

| Ligne | Signification |
|-------|---------------|
| `Odace SFSP RX uuid=… model=… data=…` | Trame reçue d'un module |
| `Odace SFSP TX […] uuid=… ac=…` | Commande envoyée |
| `Send to BLE […]: …` | Trame hexadécimale émise |
| `Association de <uuid> : …` | Étapes d'une association : appui reçu, trame envoyée, réponse du module. Voir [Suivre l'association](Gestion-des-modules#suivre-lassociation-dans-les-journaux) |
| `Binding de … mémorisé` | Module vu en mode apprentissage |
| `Frame from unknown device … - ignored` | Trame d'un module non enregistré |
| `pairing ok`, `pairing denied`, `paired`, `unpaired` | Réponse du module à une association |

Deux questions suffisent à orienter la plupart des diagnostics :

- **Des lignes `RX` apparaissent-elles** quand on agit sur le module ? Sinon, le problème est côté réception.
- **Une ligne `TX` apparaît-elle** quand on commande l'entité ? Si oui et que le module ne réagit pas, le problème est côté émission ou association.

## Symptômes courants

### Le module n'apparaît pas à l'ajout

- Le module doit clignoter rouge et vert. Sinon, appuyer une fois sur son bouton.
- Ouvrir l'écran **Ajouter un module** après l'appui, dans les 60 secondes. S'il était déjà ouvert, le fermer et le rouvrir.
- La réception passe par l'intégration **Bluetooth** de Home Assistant : vérifier que l'adaptateur ou le proxy ESP32 y est actif et à portée du module.
- À défaut, ajouter le module en [saisie manuelle](Gestion-des-modules#saisie-manuelle) avec l'UUID de son étiquette.

### Le module ajouté reste en mode apprentissage

Le module clignote toujours après **Ajouter un module** et n'obéit pas.

- Lire les lignes `Association de <uuid> : …` dans les journaux : elles indiquent si l'appui a été reçu, si la trame est partie et si le module a répondu.
- `aucune réponse du module` : vérifier qu'il clignote encore, puis appuyer à nouveau sur son bouton. La trame repart tant qu'il est « à associer » (30 minutes).
- `module déjà associé, rien n'est envoyé` : utiliser **Configurer → Réassocier un module**.
- Avant la version 2.2.1, la méthode **Noyau Linux** ne pouvait pas associer un module : mettre à jour.

### L'état remonte, mais les commandes sont sans effet

Le module ne reconnaît pas le contrôleur.

- Le module n'est pas associé : utiliser **Configurer → Réassocier un module**, puis appuyer sur son bouton. Voir [Réassocier un module](Gestion-des-modules#réassocier-un-module).
- La MAC du contrôleur est fausse ou vaut `00:00:00:00:00:00` : la corriger dans les [Paramètres avancés](Parametres-avances#clé-jeedom-et-mac-du-contrôleur).
- La clé a changé depuis l'association, ou ne correspond pas à celle de Jeedom.
- Le contrôleur a été remplacé : voir [Changer de contrôleur](Controleur-Bluetooth#changer-de-contrôleur).

### Aucune trame n'est émise

- **Mode local** : un message `hcitool failed` indique que l'outil est absent ou que l'adaptateur est inaccessible. En machine virtuelle, vérifier que la clé USB est bien passée à la VM.
- `hcitool bloqué plus de 5 s` : l'adaptateur ne répond plus (clé USB qui décroche). Débrancher et rebrancher l'adaptateur, ou redémarrer l'hôte.
- `le contrôleur refuse la trame en mode legacy` : l'adaptateur Bluetooth 5 a refusé l'émission. La commande est signalée en erreur ; essayer la méthode **Noyau Linux**.
- **Mode ESPHome** : un message `Service ESPHome '…' introuvable` indique que le firmware n'expose pas le service ou que l'ESP32 est hors ligne. Voir [Configuration ESPHome](Configuration-ESPHome#en-cas-de-problème).

### Les commandes cessent après un redémarrage (mode local)

L'interface `hci` a probablement été renumérotée, souvent avec une interface fantôme d'adresse `00:00:00:00:00:00` à côté de l'adaptateur réel. L'intégration bascule seule sur la bonne interface et le signale par un avertissement `basculement sur hciX`. Un adaptateur réel éteint est rallumé. Avant la version 2.2.1, cette détection échouait : mettre à jour.

Si ce n'est pas le cas, resélectionner l'adaptateur via **Configurer → Modifier le contrôleur Bluetooth** (l'interface fantôme y est refusée), puis vérifier la MAC dans les paramètres avancés.

Si le problème persiste, essayer la méthode d'émission **Noyau Linux** dans les [Paramètres avancés](Parametres-avances#méthode-démission) : elle lit l'état de l'adaptateur directement auprès du noyau.

### Un module ne répond que de temps en temps

- Portée insuffisante : rapprocher le contrôleur, ou passer à un ESP32 placé près des modules.
- Clé USB Bluetooth branchée directement sur le serveur : une rallonge USB l'éloigne des perturbations.

### Les lumières s'allument l'une après l'autre

C'est normal. Chaque commande occupe le contrôleur environ 0,6 seconde et les envois sont mis en file.

### Tout est affiché éteint après un redémarrage

Depuis la version 2.1.1, les lumières, prises, actionneurs et volets reprennent leur dernier état connu au redémarrage. Avec une version antérieure, les états se rétablissent à la première trame de chaque module.

### L'état affiché ne correspond pas au module

Home Assistant affiche le nouvel état dès l'envoi de la commande. Si le module n'a pas reçu la trame, sa prochaine annonce corrige l'affichage (depuis la version 2.1.1). Si l'écart persiste, le module n'émet plus : vérifier la portée.

### Une commande affiche une erreur

Depuis la version 2.1.1, une commande qui n'a pas pu être émise (interface Bluetooth absente, service ESPHome introuvable, clé invalide) affiche une erreur au lieu de changer l'état en silence. Le détail est dans les journaux.

### La position du volet est inconnue

Le volet n'est pas calibré. Seuls les états ouvert et fermé sont alors remontés. La calibration se fait sur le module, selon sa notice.

### « UUID invalide »

L'UUID fait 6 caractères hexadécimaux. Vérifier le format sélectionné : **logs/Jeedom** (`9c0300`) ou **étiquette module** (`00039c`), qui sont l'inverse l'un de l'autre.

### Le type détecté est incorrect

Le corriger dans **Configurer → Modifier un module**. L'entité est recréée dans le bon domaine.

## FAQ

**Faut-il une passerelle Schneider ?**
Non. Un adaptateur Bluetooth ou un ESP32 suffit.

**Peut-on garder les associations directes entre interrupteurs et actionneurs ?**
Oui. Elles continuent de fonctionner, même Home Assistant arrêté, et l'état des actionneurs remonte dans Home Assistant.

**Peut-on utiliser Jeedom et Home Assistant en même temps ?**
Ce n'est pas conseillé : deux contrôleurs qui partagent la même clé et la même MAC peuvent se gêner. Arrêter le démon `beagle` avant de basculer.

**La variation d'éclairage est-elle gérée ?**
Non. Les éclairages sont pilotés en tout ou rien.

**Où sont stockés les modules ?**
Dans la configuration de l'intégration, donc dans les sauvegardes de Home Assistant. Un [export](Parametres-avances#export-et-import-des-modules) en donne une copie lisible.

## Signaler un problème

Ouvrir une issue sur le [dépôt GitHub](https://github.com/slemeur91/odace_sfsp/issues) avec :

- la description du problème : ce qui est attendu, ce qui se produit ;
- le type de module (`switch`, `dcl`, `generic`…) et son UUID ;
- le mode du contrôleur (local ou ESPHome) et son modèle ;
- les logs de débogage ;
- la version de l'intégration et celle de Home Assistant.

Depuis la version 2.2.2, la clé Jeedom est masquée dans les logs de l'intégration. Avec une version antérieure, la masquer avant de publier des logs : elle apparaît lors d'une association, notamment dans les lignes `Send to BLE` et `Final payload is`, ainsi que dans le compte rendu de `test_send` avec `ac: pair`.
