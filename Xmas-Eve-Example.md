This program slowly alternates a light/group between red and green.

    huebot run xmas-eve.yml --group="Living Room"

```yaml
initial:
  switch: on
  device: $1
  time: 0

loop: true

transitions:
  - device: $1
    hue: 160
    sat: 225
    bri: 254
    time: 40
    wait: 80

  - device: $1
    hue: 28000
    sat: 225
    bri: 254
    time: 40
    wait: 80
```