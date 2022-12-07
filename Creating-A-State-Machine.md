This guide will teach you how to create a state machine within Home Assistant, and how to link the states in that machine to different scenes in HomeAssistant.

## Important Terms:
- State Machine: A system that moves between predefined states, and can support actions before/during/after transitions between states.
- Scenes: A HomeAssistant feature that allows the current state of several entities/devices/areas to be set to a predefined state.
- Automation: A HomeAssistant feature that allows a user to utilize powerful and complex functions through a simplified UI
- Helpers: A HomeAssistant feature that allows a user to create custom-defined entities within HomeAssistant
- Input Select: A HomeAssistant helper type that allows a user to create pre-defined options
- Entity ID: A unique ID that is used to make changes to an entity

## The Guide

Follow these steps to create a state machine of your own, the way DARE does.

### Step 1

Go to your [helpers page](https://my.home-assistant.io/redirect/helpers/) and create a helper of type `Dropdown`. Give it whatever name you desire, and set the options your state machine will have. My usual set of options includes `Off, Passive, Movie, Meeting`. 

**Remember, capitalization counts.**

Once it is created, take note of the entity ID. You may want to alter this ID for a future step, but we'll get there when we get there. For the sake of our guide, we shall refer to the created entity ID as `input_select.bedroom_mode`.

### Step 2

Add the following automation to your configuration.

[Selects Follows Select](https://gist.githubusercontent.com/daredoes/26108f1985f33b59d03c8c64be8e6f21/raw/9d0e67608d16c61aaddd845e20f8b7631a011bf3/select_follows_select.yaml): A blueprint that allows you to choose an input select as a leader, and other input_selects or selects as followers. When the leader has an option selected, any input_select or select that can be set to that option will be as well. 

Two additional features exist in the blueprint, **Scene Follow** and **Reset Mode Name**.
- Scene Follow: If enabled, when the leader has an option chosen, the blueprint will automatically activate a scene with the name `scene.{input_select_leader_id}_{input_select_leader_mode}`. If we have an input select `input_select.bedroom_mode` that we set to "Off", this feature will activate the scene `scene.bedroom_mode_off`
- Reset Mode Name: If an option is provided, when the leader has an option chosen, the leader will have its option reset instantly to the provided option, while all followers will stay on the original mode select. Example: Having a "Pending" mode that represents "No selected Mode"

[Instructions on how to import a blueprint here](https://www.home-assistant.io/docs/automation/using_blueprints/#importing-blueprints)

### Step 3
Create [a new automation](https://my.home-assistant.io/redirect/automations/) using the "Select Follows Select" blueprint.

Select `input_select.bedroom_mode` as your entity ID (or whatever you are using). Enable the "scene follow" setting. This is all we need to do for now. If you know what you're doing, you can fill out the rest of the details during this step.

### Step 4
Create [a new scene](https://my.home-assistant.io/redirect/scenes/) called `Bedroom Mode: Off`, the name isn't too important but the entity ID it generates is. Customize the scene to fit your needs for the room/mode.

Save your scene(s).

### Step 5
Change the input_select option, and watch the scene get activated, or any other input_selects/selects have their options selected.


## You now have a state machine. Write new automations to customize what happens before/during/after state changes