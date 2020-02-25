## Getting Started with Home Assistant

[Home Assistant](http://home-assistant.io) is an open source home automation framework. The [Getting started guide](https://www.home-assistant.io/getting-started/) has a great walkthrough to get a dedicated Raspberry Pi server running on your local network. You can then connect supported smart devices, e.g. Google Home Mini, Philips Hue lights, Wemo switches.

## Adding Automations

Potter Pi leverages [Home Assistant Automations](https://www.home-assistant.io/getting-started/automation/) to trigger actions based on the cast spell. It's very easy to customize based on whatever smart devices you have in your home.

Here's a list of the automations created for this project as of this writing:

![Home Assistant Automation Editor](https://media.githubusercontent.com/media/estherjk/potter-pi/master/assets/home-assistant-automation-editor.png)

This image shows the actions for casting Lumos:

![Home Assistant Automation Editor](https://media.githubusercontent.com/media/estherjk/potter-pi/master/assets/home-assistant-lumos.png)

## Using the Automations

Update the `triggers` dictionary in `hass/triggers.py`. The keys are the spells and the values are the Home Assistant entity IDs:

```py
triggers = {
    'lumos': 'automation.potter_pi_spell_lumos',
    'nox': 'automation.potter_pi_spell_nox',
    'revelio': 'automation.potter_pi_spell_revelio'
}
```