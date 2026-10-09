# Automatisations

Les modules commandables s'utilisent comme n'importe quelle lumière, commutateur ou volet de Home Assistant. Cette page porte surtout sur les **interrupteurs**, qui servent de déclencheurs.

Les identifiants d'entité des exemples (`event.interrupteur_salon`, `light.plafonnier_salon`…) sont à remplacer par les vôtres.

## Principe

Un interrupteur Odace est une entité `event`. À chaque appui, son état prend l'horodatage de l'appui et son attribut `event_type` indique l'action (`toggle`, `on`, `up`…). La liste complète est dans [Types de modules et entités](Types-de-modules-et-entites#switch--interrupteur-sans-fil).

Une automatisation se déclenche donc sur le **changement d'état** de l'entité, puis filtre sur `event_type` si nécessaire.

L'option `not_from: unavailable` évite un déclenchement parasite au redémarrage de Home Assistant.

## Depuis l'interface

1. **Paramètres → Automatisations et scènes → Créer une automatisation**.
2. Déclencheur **Entité → État**, choisir l'interrupteur, laisser « de » et « à » vides.
3. Ajouter l'action voulue.

## Basculer une lumière

```yaml
alias: "Interrupteur salon : bascule du plafonnier"
triggers:
  - trigger: state
    entity_id: event.interrupteur_salon
    not_from: unavailable
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.event_type == 'toggle' }}"
actions:
  - action: light.toggle
    target:
      entity_id: light.plafonnier_salon
```

La lumière ciblée peut être de n'importe quelle marque : c'est l'intérêt de passer par Home Assistant plutôt que par une association directe entre modules.

## Piloter un volet avec montée, descente et arrêt

```yaml
alias: "Interrupteur chambre : volet"
triggers:
  - trigger: state
    entity_id: event.interrupteur_volet_chambre
    not_from: unavailable
actions:
  - choose:
      - conditions: "{{ trigger.to_state.attributes.event_type == 'up' }}"
        sequence:
          - action: cover.open_cover
            target:
              entity_id: cover.volet_chambre
      - conditions: "{{ trigger.to_state.attributes.event_type == 'down' }}"
        sequence:
          - action: cover.close_cover
            target:
              entity_id: cover.volet_chambre
      - conditions: "{{ trigger.to_state.attributes.event_type == 'stop' }}"
        sequence:
          - action: cover.stop_cover
            target:
              entity_id: cover.volet_chambre
```

## Lancer une scène Home Assistant

```yaml
alias: "Interrupteur entrée : départ"
triggers:
  - trigger: state
    entity_id: event.interrupteur_entree
    not_from: unavailable
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.event_type == 'scene_out' }}"
actions:
  - action: scene.turn_on
    target:
      entity_id: scene.depart
```

## Positionner les volets à heure fixe

```yaml
alias: "Volets à mi-hauteur le matin"
triggers:
  - trigger: time
    at: "07:30:00"
actions:
  - action: cover.set_cover_position
    target:
      entity_id:
        - cover.volet_chambre
        - cover.volet_salon
    data:
      position: 50
```

Les commandes sont émises l'une après l'autre, à raison d'environ 0,6 seconde par module.

## Réagir à un changement d'état d'un module

Un module commandé directement par un interrupteur qui lui est associé remonte quand même son état. On peut donc s'en servir comme déclencheur :

```yaml
alias: "Plafonnier allumé : allumer la lampe d'appoint"
triggers:
  - trigger: state
    entity_id: light.plafonnier_salon
    from: "off"
    to: "on"
actions:
  - action: light.turn_on
    target:
      entity_id: light.lampe_appoint
```

## Commande brute

Pour une commande que les entités n'exposent pas, utiliser [`odace_sfsp.send_command`](Services#send_command).
