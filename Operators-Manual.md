# Operator’s Manual for Angaria 1.0.0

Use matching Angaria programs and tools on the Session's host. Check the native format and platform compatibility before attaching to a Session from an earlier build. For an incompatible Session or a change to sealed topology, create a fresh Session and keep any history you still need with its matching build. [Native compatibility](https://github.com/smangano/angaria/blob/v1.0.0/docs/milestones/milestone-10-native-qualification.md#reusing-a-session)

## Validate before starting

From a built checkout, validate TOML directly or convert supported JSON, XML, or YAML input to TOML through the same validator. YAML conversion requires the pinned PyYAML dependency. [Configuration commands and supported inputs](https://github.com/smangano/angaria/blob/v1.0.0/docs/configuration-tools.md)

```sh
./build/angaria_config validate settings.toml
python3 ./build/angaria_convert.py json settings.json converted.toml
```

## Inspect a running Session

Replace the directory, Task name, and Queue name with values from your configuration. [Operator inspection reference](https://github.com/smangano/angaria/blob/v1.0.0/docs/operator-inspection.md)

```sh
./build/angaria_inspect --session SESSION_DIRECTORY
./build/angaria_inspect --producer-status SESSION_DIRECTORY TASK_NAME
./build/angaria_inspect --queue-pressure SESSION_DIRECTORY QUEUE_NAME
```

- **Session inspection** lists the configured topology and Task claims. Use an application heartbeat or health check to determine if a claimed Task is responding.
- **Producer status** shows recording bytes, records, and retained history bounds. Use it to alert before a producer reaches its configured capacity or exhausts available disk.
- **Queue pressure** compares acceptance and transport-credit return. For ephemeral Queues, compare samples within the same `generation`.

## Replay retained history

The example reads one recorded Queue through an inclusive sequence range. Omit the end sequence to read through the captured boundary. Replay of an expired range or an ephemeral Queue returns `HistoryUnavailable`. [Replay, retention, and scan limits](https://github.com/smangano/angaria/blob/v1.0.0/docs/operator-inspection.md#replay-an-accepted-sequence-range)

```sh
./build/angaria_inspect --replay SESSION_DIRECTORY QUEUE_NAME 1 100
```

The output includes the initial publication timestamp, `published_ns`, and accepted Queue sequences. For each destination's enqueue timestamp, read `LoggedAcceptanceOutcome::_enqueuedAt` through the C++ archive cursor. Both enqueue and dequeue timestamps are available in the live received message header. Required mode also retains the latest dequeue timestamp in separate consumer progress. [Replay renderer](https://github.com/smangano/angaria/blob/v1.0.0/src/log.cpp#L545-L569) · [Archive outcome](https://github.com/smangano/angaria/blob/v1.0.0/include/angaria/log.h#L34-L50) · [Live header](https://github.com/smangano/angaria/blob/v1.0.0/include/angaria/message.h#L24-L39) · [Required progress](https://github.com/smangano/angaria/blob/v1.0.0/docs/recorded-acknowledged-progress.md#mutable-state-and-images)

For a complete runbook example, start the five-process application, observe Queue pressure and capacity, stop the processes, and replay the Audit orders. [Release walkthrough](https://github.com/smangano/angaria/blob/v1.0.0/docs/trading-walkthrough.md)
