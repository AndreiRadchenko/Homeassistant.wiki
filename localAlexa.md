# Cofigure access to homeassistant from alexa

[YouTube instruction](https://www.youtube.com/watch?v=Ww2LI59IQ0A&t=3s)

[Lambda function](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/nVirginiaAlexaLambda?tab=code) | [My SmartHome alexa skill](https://developer.amazon.com/alexa/console/ask/build/prebuilts/config/amzn1.ask.skill.3e7684ba-368f-451f-be7b-08b41be05fad/development/en_US/smartHome)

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

- Check [alexa token](https://radchenko.duckdns.org/profile/security) in homeassistant, and paste it in lambda environment variable `LONG_LIVED_ACCESS_TOKEN` 

- In Alexa app link your "My SmartHome" skill with your account, and enter login and password for access homeassistant.