
[Servo](https://github.com/Netflix/servo) is an alternative client monitoring
library that is also developed by Netflix. Originally spectator was an
experiment for a simpler API that wrapped servo. It was done as a separate
project to avoid breaking backwards compatibility for servo.

From a user perspective, both will be supported for a long time, but most
of our efforts for future improvement will go to spectator. For new code it
is recommended to use the spectator API. If running
[at Netflix](Netflix Integration) the correct bindings will be in place
for both servo and spectator.

# Differences


## Simpler API

## More opinionated

timer units
percentiles
non-numeric data

## Pluggable registries

# Migration

If you want to migrate from the servo API to the spectator API, then this
section provides some guides on how servo constructs can be ported over.


