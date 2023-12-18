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

### Color

Color can be defined three ways: hue/saturation/brightness, X/Y coordinates, or color temperature.

**hue/sat/bri**

* hue is 0-65535, with 0 and 65535 being reds, and ~30000 being greens.
* sat is 0-254, with 254 being full saturation.
* bri is 0-254, with 254 being full brightness.

**xy TODO**

**color temp TODO**

### Time

You can specify how many seconds a transition should take with the `time` field, down to tens of a second.

```yaml
time: 3.5
```

If `time` is omitted, Hue devices default to 0.4 seconds.