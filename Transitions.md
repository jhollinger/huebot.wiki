A transition defines a state that your lights should be in. Your program will define one or more transitions for your lights to cycle through.

## Device Options

These options define which lights/groups the transition affects. At least one option must be given.

**light**

The ID or name of the light that this transition applies to.

**lights**

An array of light IDs or names that this transition applies to. The transition will be applied to all lights at the same time.

**group**

The ID or name of the group/room that this transition applies to.

**groups**

An array of group/room IDs or names that this transition applies to. The transition will be applied to all groups at the same time.

**device**

The variable name of a light or group that was given on the command line. They are named `$1`, `$2`, `$3`, etc. The special variable `$all` can be used to reference all lights/groups that were given.

**devices**

An array of variable names for lights/groups that were given on the command line. They are named `$1`, `$2`, `$3`, etc.

## Duration options

**time**

Length of time the lights should take to transition (defaults to 4). The unit is tenths of a second. So 1 = 0.1s, 5 = 0.5s, 10 = 1.0s, 11 = 1.1s, etc.

**wait**

Wait for this length of time before beginning the next transition. The unit is tenths of a second. So 1 = 0.1s, 5 = 0.5s, 10 = 1.0s, 11 = 1.1s, etc.

**parallel**

Defines an array of nested transitions that will be execute in parallel. This is how you would get multiple lights to different things in the same step. See [Parallel Transitions](parallel-transitions) for examples and more details.

## Color options

The light color can be defined three ways: hue/saturation/brightness, X/Y coordinates, or color temperature.

**hue/sat/bri**

* hue is 0-65535, with 0 and 65535 being reds, and ~30000 being greens.
* sat is 0-254, with 254 being full saturation.
* bri is 0-254, with 254 being full brightness.

**xy TODO**

**color temp TODO**

## Example using all options

Some of these options conflict, but it shows how each is used. `parallel` is excluded. See [Parallel Transitions](parallel-transitions) for examples of that.

```yaml
transitions:
  # the first transition
  - light: Bookshelf Left
    lights:
      - Bookshelf Left
      - Bookshelf Right

    group: Living Room
    groups:
      - Living Room
      - Master Bedroom

    device: $all
    devices:
      - $1
      - $2

    time: 30
    wait: 50

    # TODO color options

  # the second transition
  - light: Bookshelf Right
    ...
```