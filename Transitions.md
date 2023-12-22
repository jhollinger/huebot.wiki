A transition defines a state that your lights should be in. Your program will define one or more transitions for your lights to cycle through.

Here's a simple program with two transitions:

```yaml
serial:
  # apply to all devices passed in as args
  devices:
    inputs: $all
  steps:
    - transition:
        # turn the light on and bright red
        state:
          on: true
          bri: 254
          hue: 160
          sat: 254
        # pause for 1 min
        pause:
          after: 60

    - transition:
        # slowly dim the lights over 30 seconds
        state:
          bri: 100
          time: 30
```

## devices

A transition must specify which devices (lights, groups) it runs on. See [Devices](./Devices) for more details.

In the example above, you'll notice that neither _transition_ block defines _devices_. Since both transitions were operating on the same devices, we moved _devices_ up into the _serial_ block. If a step doesn't define _devices_, it will inherit it from a parent [serial or parallel](./Serial-and-Parallel) block.

## state

The `state` object tells the lights to be on/off, what colors to be, how bright and saturated, and how long to make the transition.

### On/Off

```yaml
on: true
on: false
```

### Brightness

```yaml
bri: 0   # nearly off
bri: 254 # full brightness
```

For convenience, Huebot also allows brightness to be given as a percent:

```yaml
bri: 0%   # nearly off
bri: 100% # full brightness
```

### Time

You can specify how many seconds a transition should take with the `time` field, down to tens of a second.

```yaml
time: 3.5
```

If `time` is omitted, Hue devices default to 0.4 seconds.

### Color

Color can be defined three ways: hue/saturation, X/Y coordinates, or color temperature.

#### Hue/Sat

* hue is 0-65535, with 0 and 65535 being reds, and ~30000 being greens.
* sat is 0-254, with 254 being full saturation.

```yaml
hue: 65535
sat: 254
```

#### X/Y Coordinates

You can map RGB values to color coordinates using [tools like this](https://viereck.ch/hue-xy-rgb/).

```yaml
xy:
  - 0.163 # x
  - 0.074 # y
```

#### Color Temperature

For white Hue lights, you can set the color temperature using the [Mired](https://en.wikipedia.org/wiki/Mired) `ct` field.

```yaml
ct: 500 # warmest
ct: 153 # coolest
```

For convenience, Huebot provides the `ctk` field, using the more familiar Kelvin color temperature scale.

```yaml
ctk: 2000 # warmest
ctk: 6530 # coolest
```

## Wait

By default, Huebot waits until a transition is complete before continuing. You can override this with `wait`:

```yaml
transition:
  wait: false
  state:
    ...
```

## Pause

Transitions may have a _pause_, which tells Huebot to wait N seconds before and/or after the transition.

```yaml
transition:
  pause:
    before: 2
    after: 5.2
  state:
    ...
```

Random times may also be used:

```yaml
transition:
  pause:
    before:
      random:
        min: 1.5
        max: 5.5
    after:
      random:
        min: 5
        max: 60
  state:
    ...
```