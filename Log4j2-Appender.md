## Metrics

### log4j.numMessages

Counters showing the number of messages that have been passed to the appender.

**Unit:** messages/second

**Dimensions:**

* `appender`: name of the spectator appender.
* `loglevel`: standard log level of the events.

### log4j.numStackTraces

Counter for the number of messages with stack traces written to the logs. This will only be collected if the `ignoreExceptions` flag is set to false for the appender.

**Unit:** messages/second

**Dimensions:**

* `appender`: name of the spectator appender.
* `loglevel`: standard log level of the events.
* `exception`: simple class name for the exception that was thrown.
* `file`: file name for where the exception was thrown.