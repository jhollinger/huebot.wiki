A _loop_ tells a [serial or parallel block](./Serial-and-Parallel) to repeat itself. The loop below tells the serial steps to repeat 10 times.

```yaml
serial:
  loop:
    count: 10
  devices:
    inputs: $all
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
```

## Infinite loops

Infinite loops will repeat forever until the program is killed.

```yaml
serial:
  loop:
    infinite: true
  steps:
    ...
```

## Counted loops

Counted loops will run N times.

```yaml
serial:
  loop:
    count: 52
  steps:
    ...
```

## Random loops

Runs a random number of times within a given range.

```yaml
serial:
  loop:
    random:
      min: 3
      max: 13
  steps:
    ...
```

## Timer loops

Timer loops will run for a specified number of minutes and/or hours. You may specify _hours_, _minutes_, or both.

```yaml
serial:
  loop:
    timer:
      hours: 1
      minutes: 30
  steps:
    ...
```

## Deadline loops

Deadline loops run until a certain time of day (local timezone).

If _date_ is omitted, the current date is used. If _time_ is omitted, _"00:00"_ is used. Don't forget the quotes!

```yaml
serial:
  loop:
    until:
      date: "2023-12-05" # Dec 5, 2023
      time: "14:30"      # 2:30pm
  steps:
    ...
```

## Pauses

Any type of loop may have a _pause_, which tells Huebot to wait N seconds before and/or after every loop iteration.

```yaml
serial:
  pause:
    before: 2
    after: 5.2
  steps:
    ...
```

Random times may also be used:

```yaml
serial:
  pause:
    before:
      random:
        min: 1.5
        max: 5.5
    after:
      random:
        min: 5
        max: 60
  steps:
    ...
```