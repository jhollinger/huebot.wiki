_serial_ and _parallel_ blocks are the heart of Huebot programs. A _serial_ block defines a set of steps that run one after the other. A _parallel_ block defines a set of steps that run at the same time.

Either may specify one of [several types of loops](./Loops), causing the steps to be repeated for some amount of time.

A _pause_ may be defined, telling Huebot to wait N seconds after all steps (and loops) are finished before moving on.

The steps in a _serial_ or _parallel_ block don't have to be [transitions](./Transitions) - they can also be nested _serial_ or _parallel_ blocks. These simple rules allow for arbitrarily complex Huebot programs.

## Nested loop example

This example has an outer _serial_ block in an infinite loop. It will run its steps in order, over and over, until the program is killed.

```yaml
serial:
  loop:
    infinite: true
  steps:
    # The first step is some transition
    - transition:
        devices:
          ...
        state:
          ...

    # The second step is a parallel block that loops for one hour.
    # It has three steps that will run together. Each of these three
    # steps is its own serial block.
    - parallel:
        loop:
          timer:
            hours: 1
        pause:
          after: 90
        steps:
          # Parallel step 1 (runs three serial steps)
          - serial:
              devices:
                ...
              steps:
                - transition:
                    state:
                      ...
                - transition:
                    state:
                      ...
                - transition:
                    state:
                      ...

          # Parallel step 2 (runs two serial steps)
          - serial:
              devices:
                ...
              steps:
                - transition:
                    state:
                      ...
                - transition:
                    state:
                      ...

          # Parallel step 3 (runs four serial steps)
          - serial:
              devices:
                ...
              steps:
                - transition:
                    state:
                      ...
                - transition:
                    state:
                      ...
                - transition:
                    state:
                      ...
                - transition:
                    state:
                      ...
```