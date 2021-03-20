## Filters

[**selectattr**]() selects all entities that match a certain pattern and discards all others. Syntax: `input|selectattr(attribute, test inputs)`

Examples:
* Filter motion sensors from all binary sensors and list them: 
```Jinja
{{ states.binary_sensor|selectattr('attributes.device_class', 'eq', 'motion')|list }}
```
`states.binary_sensor` returns all motion sensors, `|selectattr(...)` filters the sensors that satisfy the test `'attributes.device_class', 'eq', 'motion'`: the device class is *eq*ual to motion.
* Find all entities that are unavailable and display the time of the entity that most recently became unavailable: 
'{{ states|selectattr('state', 'in', ['unavailable','unknown','none'])|map(attribute='last_changed')|max }}'



```YAML
  - platform: template
    sensors:
      last_triggered_motion_sensor:
        friendly_name: Last Triggered Motion Sensor
        icon_template: mdi:motion-sensor
        value_template: >-
          {%- set lastchangedtime = (states.binary_sensor|selectattr('attributes.device_class','eq','motion')|rejectattr('entity_id', 'in', ['binary_sensor.entry_motion_combined', 'binary_sensor.livingroom_motion_combined', 'binary_sensor.study_motion_combined'])|map(attribute='last_changed')|max) %}
          {{ states.binary_sensor|selectattr('attributes.device_class','eq','motion')|selectattr('last_changed', 'eq', lastchangedtime)|map(attribute='attributes.friendly_name')|list|join(', ') }}
        attribute_templates:
          time: >-
            {%- set lastchangedtime = (states.binary_sensor|selectattr('attributes.device_class','eq','motion')|rejectattr('entity_id', 'in', ['binary_sensor.entry_motion_combined', 'binary_sensor.livingroom_motion_combined', 'binary_sensor.study_motion_combined'])|map(attribute='last_changed')|max) %}
            {{ lastchangedtime|as_timestamp|timestamp_custom('%d-%m-%Y %H:%M:%S') }}
          timestamp: >-
            {%- set lastchangedtime = (states.binary_sensor|selectattr('attributes.device_class','eq','motion')|rejectattr('entity_id', 'in', ['binary_sensor.entry_motion_combined', 'binary_sensor.livingroom_motion_combined', 'binary_sensor.study_motion_combined'])|map(attribute='last_changed')|max) %}
            {{ lastchangedtime }}
          entity_id: >-
            {%- set lastchangedtime = (states.binary_sensor|selectattr('attributes.device_class','eq','motion')|rejectattr('entity_id', 'in', ['binary_sensor.entry_motion_combined', 'binary_sensor.livingroom_motion_combined', 'binary_sensor.study_motion_combined'])|map(attribute='last_changed')|max) %}
            {{ states.binary_sensor|selectattr('attributes.device_class','eq','motion')|selectattr('last_changed', 'eq', lastchangedtime)|map(attribute='entity_id')|list|join(', ') }}
```
