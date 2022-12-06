The following yaml can be placed into the raw configuration of a template dashboard to provide a starter set of templates.

These templates currently include:
 - `update-button`, a card that can be clicked to update all templates on every dashboard
 - `nav-item`, a very basic usage of button using template data to link to a custom location
 - `nav-bar`, a very basic template that utilizes two templates in itself
 - `status-sunset`, a very basic entity card that shows the next time the sun will set

The yaml is as follows
```yaml
template: true
views:
  - theme: Backend-selected
    title: Update Button
    path: update-button
    badges: []
    cards:
      - type: custom:linked-lovelace-template
  - theme: Backend-selected
    title: Nav Item
    path: nav-item
    badges: []
    cards:
      - show_name: true
        show_icon: false
        type: button
        tap_action:
          action: navigate
          navigation_path: $href$
        entity: ''
        name: $name$
        show_state: false
        hold_action:
          action: none
  - theme: Backend-selected
    title: Nav Bar
    path: nav-bar
    badges: []
    cards:
      - type: horizontal-stack
        cards:
          - template: nav-item
            template_data:
              name: Home
              href: /lovelace
            show_name: true
            show_icon: false
            type: button
            tap_action:
              action: navigate
              navigation_path: /lovelace
            entity: ''
            name: Home
            show_state: false
            hold_action:
              action: none
          - template: nav-item
            template_data:
              name: Living Room
              href: /living-room
            show_name: true
            show_icon: false
            type: button
            tap_action:
              action: navigate
              navigation_path: /living-room
            entity: ''
            name: Living Room
            show_state: false
            hold_action:
              action: none
  - theme: Backend-selected
    title: 'Status: Sunset'
    path: status-sunset
    badges: []
    cards:
      - type: entity
        entity: sun.sun
        attribute: next_setting
        name: Next Sun Setting

```