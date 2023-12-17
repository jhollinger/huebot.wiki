Each program is one `STEP` (with potentially infinite nested `STEP`s) as defined below.

```
STEP

STEP = TRANSITION | SERIAL | PARALLEL

TRANSITION
transition:
  DEVICES?
  PAUSE?
  STATE

SERIAL
serial:
  LOOP?
  DEVICES?
  PAUSE?
  steps: STEP[]

PARALLEL
parallel:
  LOOP?
  DEVICES?
  PAUSE?
  steps: STEP[]

DEVICES
devices:
  GROUPS?
  LIGHTS?
  INPUTS?

GROUPS
groups:
  - Downstairs
  - Upstairs

LIGHTS
lights:
  - Lamp 1
  - Lamp 2

INPUTS
inputs: $all | inputs:
                 - $1
                 - $2

PAUSE
pause: 5 # seconds

LOOP = INFINITE_LOOP | COUNTED_LOOP | TIMER_LOOP | DEADLINE_LOOP

INFINITE_LOOP
loop: true

COUNTED_LOOP
loop: 10

TIMER_LOOP
loop:
  timer:
    hours: 1    # optional, defaults to 0
    minutes: 15 # optional, defaults to 0

DEADLINE_LOOP
loop:
  until:
    date: "YYYY-MM-DD" # optional, defaults to current date
    time: "HH:MM"      # optional, defaults to "00:00"
```