## I have two Alexa [skills in development](https://developer.amazon.com/alexa/console/ask): 
  1. `My Home` - to access homeassistant devices in alexa app
  2. `Home notification` - for Alexa actionable notification (Alexa notifies you and handles your responses) 

***For proper work skills should be linked with account in alexa app:*** 

*More / Skills & Games / (Down page) Your Skills / Dev*

# Access to home assistant from Alexa

[HA Instruction](https://www.home-assistant.io/integrations/alexa.smart_home/) | [YouTube instruction](https://www.youtube.com/watch?v=Ww2LI59IQ0A&t=3s)

[Lambda function](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/nVirginiaAlexaLambda?tab=code) | [My Home skill](https://developer.amazon.com/alexa/console/ask/build/prebuilts/config/amzn1.ask.skill.3e7684ba-368f-451f-be7b-08b41be05fad/development/en_US/smartHome)

- ***Check [alexa token](https://radchenko.duckdns.org/profile/security) in homeassistant, and paste it in lambda environment variable `LONG_LIVED_ACCESS_TOKEN`*** 

- ***In Alexa app link "My Home" skill with your account, and enter login and password to access homeassistant***. (*More / Skills & Games / (Down page) Your Skills / Dev*)

- Add Alexa into `configuration.yaml`:

```yaml
alexa:
  smart_home:
    locale: en-US
    endpoint: https://api.amazonalexa.com/v3/events
    client_id: ***amzn1.application-oa2-client.8ae63840c3d14d24a419c2187db40a0b***
    client_secret: ***
    filter:
      include_entities:
        - light.esphome_bedroom_light
        - light.kitchen_lights
        - binary_sensor.wicket_wicket_doorbell
      include_domains:
        # - switch
        # - binary_sensor
        # - light
        # - sensor 
        # - group
        # - input_boolean
        # - fan
        # - climate
        # - cover
        # - camera
        - lock
        - script
        # - automation     
    entity_config:
      light.esphome_bedroom_light:
        name: "Bedroom light"
        description: "The light in the bedroom"
      light.kitchen_lights:
        name: "Kitchen light"
        description: "The light in the kitchen"
      light.esphome_sink_light:
        name: "Sink light"
        description: "The light in the kitchen"    
      switch.sink_light:
        display_categories: LIGHT
      binary_sensor.wicket_wicket_doorbell:
        name: "Doorbell"
        display_categories: DOORBELL
```


# Alexa media player (HACS integration)

[HACS instalation](https://hacs.xyz/docs/use/) | [Alexa Media Player](https://github.com/alandtse/alexa_media_player/wiki/Configuration#installation-and-configuration)

1. Install HACS
2. Dowload Alexa Media Player from HACS
3. Add Alexa Media Player integration from integration page (Link with your Amazon accaunt)

# Alexa actionable notification

[How to create notification skill](https://github.com/keatontaylor/alexa-actions/wiki/Alexa-Talking-to-Home-Assistant-(The-Skill)) | [`Home notification` skill](https://developer.amazon.com/alexa/console/ask/build/custom/amzn1.ask.skill.f1da36d7-bb26-417a-8c54-3d87fece5940/development/en_US/dashboard)

***For proper work skills should be linked with account in alexa app:*** *More / Skills & Games / (Down page) Your Skills / Dev*

1. Create text helper in configuration.yaml:

```yaml
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actions custom skill. Did it work?", "event": "actionable.skill.test"}'    
```

2. Create script: 

```yaml
description: Activates an actionable notification on a specific echo device
fields:
  text:
    description: The text you would like alexa to speak.
    example: What would you like the thermostat set to?
  event_id:
    description: Correlation ID for event responses
    example: ask_for_temperature
  alexa_device:
    description: Alexa device you want to trigger
    example: media_player.bedroom_echo
sequence:
  - data:
      entity_id: input_text.alexa_actionable_notification
      value: "{\"text\": \"{{ text }}\", \"event\": \"{{ event_id }}\"}"
    action: input_text.set_value
  - data:
      entity_id: "{{ alexa_device }}"
      media_content_type: skill
      media_content_id: amzn1.ask.skill.*** # <--- skill entry point
    action: media_player.play_media
```

3. Create automation you would like:

```yaml
alias: unlock wicket for visitor
trigger:
  - platform: state
    entity_id: binary_sensor.wicket_wicket_doorbell
    to: "on"
    from: "off"
action:
  - delay:
      hours: 0
      minutes: 0
      seconds: 3
      milliseconds: 0
  - data_template:
      text: would you like me to unlock wicket?
      event_id: actionable_notification_unlock_wicket # <-- event_id
      alexa_device: media_player.kitchen_echo
    action: script.activate_alexa_actionable_notification
mode: single
```

```yaml
alias: unlock wicket via actionable notification
trigger:
  - platform: event
    event_type: alexa_actionable_notification
    event_data:
      event_id: actionable_notification_unlock_wicket # <-- event_id
      event_response_type: ResponseYes
action:
  - entity_id: lock.wicket_wicket_lock
    action: lock.unlock
```


