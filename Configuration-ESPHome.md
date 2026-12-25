# Configuration ESPHome

En mode ESPHome, un ESP32 joue deux rôles :

- **Émission** : il expose un service `odace_send` que l'intégration appelle pour diffuser une trame.
- **Réception** : il relaie à Home Assistant les trames émises par les modules, en tant que proxy Bluetooth.

## Matériel

Un ESP32 ou un ESP32-S3. L'ESP32-C3 est indiqué comme non compatible dans les notes du projet.

Placer l'ESP32 au plus près des modules Odace : c'est tout l'intérêt de ce mode.

## Service d'envoi `odace_send`

Ajouter ce service à la section `api:` du fichier YAML de l'ESP32 :

```yaml
api:
  encryption:
    key: !secret api_encryption_key
  services:
    - service: odace_send
      variables:
        payload: string
      then:
        - lambda: |-
            std::vector<uint8_t> data;
            for (size_t i = 0; i + 1 < payload.size(); i += 2)
              data.push_back((uint8_t)strtol(payload.substr(i, 2).c_str(), nullptr, 16));
            esp_ble_gap_config_adv_data_raw(data.data(), data.size());
            esp_ble_adv_params_t p{};
            p.adv_int_min = p.adv_int_max = 0x20;
            p.adv_type    = ADV_TYPE_NONCONN_IND;
            p.own_addr_type = BLE_ADDR_TYPE_PUBLIC;
            p.channel_map = ADV_CHNL_ALL;
            esp_ble_gap_start_advertising(&p);
            delay(500);
            esp_ble_gap_stop_advertising();
```

Le service reçoit la trame sous forme de chaîne hexadécimale (62 caractères), la convertit en octets et la diffuse pendant 500 ms en annonce Bluetooth non connectable. C'est le comportement du démon Jeedom d'origine.

Deux points à respecter :

- la variable doit s'appeler `payload` et être de type `string` ;
- l'adresse d'émission doit rester l'adresse publique de l'ESP32 (`BLE_ADDR_TYPE_PUBLIC`), car c'est elle qui sert à signer les trames.

Le nom du service est libre : il suffit de sélectionner le bon lors de l'ajout du contrôleur.

## Réception des trames

Activer le proxy Bluetooth en écoute passive, ce qui suffit pour les modules Odace :

```yaml
bluetooth_proxy:
  active: false
```

L'ESP32 doit aussi apparaître comme source dans l'intégration **Bluetooth** de Home Assistant.

## Ajout dans Home Assistant

1. Flasher l'ESP32 et l'ajouter par l'intégration **ESPHome**.
2. Vérifier dans **Outils de développement → Actions** qu'une action `esphome.<nom_de_l_esp32>_odace_send` existe.
3. Ajouter l'intégration Odace SFSP en mode ESPHome : voir [Contrôleur Bluetooth](Controleur-Bluetooth#mode-esphome).

## Fonctionnement

À chaque commande, l'intégration appelle le service une fois. Le firmware ci-dessus diffuse alors la trame pendant 500 ms, ce qui laisse au module le temps de la capter. Les commandes sont envoyées l'une après l'autre, à raison d'environ 0,55 seconde chacune.

Si un firmware personnel n'émet que brièvement à chaque appel et que des commandes sont perdues, augmenter **Nombre d'appels du service par commande** dans **Configurer → Réseau** (de 1 à 10). Jusqu'à la version 2.2.1, le service était appelé cinq fois par commande.

L'intégration retrouve l'action Home Assistant à partir du nom de l'appareil ESPHome. S'il n'y a qu'un seul ESP32 et que ce nom ne correspond pas, elle cherche parmi les actions `esphome.*` celle qui se termine par le nom du service. Avec plusieurs ESP32, elle affiche une erreur plutôt que d'utiliser un autre appareil (depuis la version 2.3.0).

L'adresse MAC Bluetooth est lue dans les informations de l'appareil ESPHome. Si elle n'y figure pas, elle est déduite de l'adresse MAC Wi-Fi (Wi-Fi + 2, convention des ESP32).

## En cas de problème

| Message dans les journaux | Cause probable |
|---------------------------|----------------|
| `Service ESPHome 'odace_send' introuvable` | Le firmware n'expose pas le service, ou l'ESP32 est hors ligne. Le message liste les actions ESPHome disponibles. |
| `ESP32 '…' hors ligne` | L'ESP32 n'est pas connecté à Home Assistant. Vérifier son alimentation et le Wi-Fi. |
| `Échec de l'envoi par l'ESP32 '…'` | L'appel du service a échoué. La cause est indiquée à la suite du message. |
| `MAC BT ESP32 introuvable` | La MAC n'a pas pu être détectée. La relever dans les logs ESPHome et la saisir dans les [Paramètres avancés](Parametres-avances). |
| `Config entry ESPHome introuvable` | L'appareil ESPHome a été supprimé puis recréé. Le resélectionner via **Configurer → Modifier la configuration ESPHome API**. |

Voir aussi [Dépannage et FAQ](Depannage-et-FAQ).
