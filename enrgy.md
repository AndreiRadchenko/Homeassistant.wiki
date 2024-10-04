# Power monitoring and energy in Home Assistant

<img src='./images/PowerSupply.png' >

## Hardware

### PZEM 004T

[Set PZEM address from tasmota Youtube](https://youtu.be/EN1HbqXi5iU?si=WqMFskNF1qvvrukD&t=190)

To connect a few PZEM modules to single ESP you need to provide unique address for each of them. Flash ESP with `tasmota` first, connect ESP with PZEM through UART (RX, TX, 3.3V or 5V, GND) and in tasmota console run command:

```bush
ModuleAddress 2
```
Default ModuleAddress 1.
Then in ESPHome script add sensor with address 1 and 2. Connect UART in parallel

### Aqara lumi plug

[ZHA-toolkit](https://github.com/mdeweerd/zha-toolkit/tree/main) | [Aqara plug zha handler](https://github.com/zigpy/zha-device-handlers/blob/dev/zhaquirks/xiaomi/aqara/plug.py#L194)

I need to know the state of lumi plug (does it has power supply right now). I've created template connectivity sensor, that pings lumi plug every 30 sec.

_templates.yaml_
```yaml      
...

- trigger:
    - platform: time_pattern
      seconds: /30
  action:
    - action: zha_toolkit.ieee_ping # <----- zha_toolkit action
      data:
        ieee: 00:15:8d:00:01:dc:0a:94 # <----- lumi plug address
      response_variable: result
    - variables:
        online: >-
          {{ (result.success) }}
  binary_sensor:
    - name: 'Charger'
      state: >-
        {{ online }}
      device_class: connectivity
```

## Energy panel in HA

[Youtube instruction](https://www.youtube.com/watch?v=PK0AQDPXG90) | [Battery template in HA](https://bootuse.com/2023/10/30/add-battery-energy-home-assistant/)