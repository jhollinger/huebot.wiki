Normally a single transition step makes only one change. By using a parallel transition, you can run multiple transitions together as a single step.

```yaml
transitions:
  # run a normal transition
  - group: Living Room
    brightness: 100
    time: 100

  # run these 3 transitions in parallel
  - parallel:
    - light: LR Lamp 1
      brightness: 254
      time: 50

    - light: LR Lamp 2
      brightness: 50
      time: 25

    - light: LR Ceiling
      brightness: 120
      time: 70

  # then run another normal one
  - group: Living Room
    brightness: 50
    time: 200
```