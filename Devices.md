[Transitions](../Transitions) require on or more Hue lights or groups to operate on. A _devices_ block must contain one or more of: `lights`, `groups`, and `inputs`.

## Lights

Reference Hue lights by name:

```yaml
transition:
  devices:
    lights:
      - LR Lamp 1
      - LR Lamp 2
  state:
    ...
```

## Groups

Reference Hue groups by name:

```yaml
transition:
  devices:
    groups:
      - Study
  state:
    ...
```

## Inputs

Lights and groups may be passed in on the command line. You can refer to them by number:

```
huebot run my-prog.yaml --light "LR Lamp 1" --group "Kitchen"
```

```yaml
transition:
  devices:
    inputs:
      - $1 # light "LR Lamp 1"
      - $2 # group "Kitchen"
  state:
    ...
```

You can also refer to **all** lights/groups that were passed in:

```yaml
transition:
  devices:
    inputs: $all
  state:
    ...
```

## Mixed

You can mix and match lights, groups, and inputs:

```yaml
transition:
  devices:
    groups:
      - Study
    lights:
      - LR Lamp 1
      - LR Lamp 2
    inputs:
      - $3
  state:
    ...
```