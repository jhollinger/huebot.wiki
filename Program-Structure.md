Here's an extremely simple program that repeatedly brightens and dims whatever lights and/or groups are passed in.

```yaml
initial:
  switch: on
  brightness: 254
  device: $all

loop: true

transitions:
  - device: $all
    brightness: 150
    time: 100
    wait: 20

  - device: $all
    brightness: 254
    time: 100
    wait: 20
```

## Sections

**initial** (optional)

When specified, this transition runs immediately on program start. It's useful to make sure your light(s) are on, but can also be used to set any other transition value.

**loop** (optional, mutually exclusive with `loops`)

When set to true, `transitions` will run in a continuous loop.

**loops** (optional, mutually exclusive with `loop`)

When set to integer N, `transitions` will loop through N times before exiting.

**transitions** (required)

Any array of state transitions for your lights and/or groups. See *Transitions* below for all options.

**final** (optional)

When specified, this transition will run after `transitions` complete. Note that if `loop: true` is set then this will never run. It accepts all normal transition values, in addition to `switch: off`.

## Transitions

A transition defines a state that your lights should be in. Note that *at least* one of `device`, `devices`, `light`, `lights`, `group` or `groups` must be given.

**light**

The ID or name of the light that this transition applies to.

**lights**

An array of light IDs or names that this transition applies to. The transition will be applied to all lights at the same time.

**group**

The ID or name of the group/room that this transition applies to.

**groups**

An array of group/room IDs or names that this transition applies to. The transition will be applied to all groups at the same time.