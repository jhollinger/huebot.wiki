### fading-sequence.yaml

Fades a sequence of 5 lights up and down in a loop.

```bash
huebot run fading-sequence.yaml -l "Light 1" -l "Light 2" -g "Group 1" -l "Light 3" -g "Group 2"
```

```yaml
serial:
  steps:
    - transition:
        devices:
          inputs: $all
        state:
          on: true
          bri: 200
          time: 2.5

    - serial:
        loop:
          timer:
            hours: 1
        steps:
          # fade down
          - serial:
              pause:
                after: 1.5
              steps:
                - transition:
                    devices:
                      inputs:
                        - $1
                    state:
                      bri: 75
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $2
                    state:
                      bri: 75
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $3
                    state:
                      bri: 75
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $4
                    state:
                      bri: 75
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $5
                    state:
                      bri: 75
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4

          # fade up
          - serial:
              pause:
                after: 1.5
              steps:
                - transition:
                    devices:
                      inputs:
                        - $5
                    state:
                      bri: 200
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $4
                    state:
                      bri: 200
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $3
                    state:
                      bri: 200
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $2
                    state:
                      bri: 200
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
                - transition:
                    devices:
                      inputs:
                        - $1
                    state:
                      bri: 200
                      time: 1.3
                    wait: false
                    pause:
                      after: 0.4
```