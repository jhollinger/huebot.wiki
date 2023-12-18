A transition defines a state that your lights should be in. Your program will define one or more transitions for your lights to cycle through.

Here is the simplest possible Huebot program: a single transition.

```yaml
transition:
  # apply to all devices passed in as args
  devices:
    inputs: $all
  # turn the light on and bright red
  state:
    on: true
    bri: 254
    hue: 160
    sat: 254
```

## devices

A transition must specify which devices (lights, groups) it runs on. If omitted, a transition will inherit any devices defined by a parent [Serial or Parallel](../Serial_and_Parallel). See [Devices](../Devices) for more details.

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
ctk: 6500 # coolest
```