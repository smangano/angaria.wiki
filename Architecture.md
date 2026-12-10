# Architecture in Angaria 1.0.0

## Sessions and endpoints

A **Session** is the local workspace shared by the application's processes. Its **Registry** is the catalog of Tasks, exact message schemas, and Queue topology. A **Task** names a participant. A running process or thread attaches to the Task and holds its claim while it operates its endpoints. Register and activate the complete topology before messaging starts. Starting messaging seals the catalog. [Session and Registry API](https://github.com/smangano/angaria/blob/v1.0.0/docs/api.md#session-creation-and-registry-attribution) · [Registration and activation](https://github.com/smangano/angaria/blob/v1.0.0/docs/api.md#registration-and-activation) · [Glossary](https://github.com/smangano/angaria/blob/v1.0.0/docs/glossary.md)

A **Queue** carries messages from a producer Task into a consumer's **Source Queue Set**. A recorded Source can select among several ready inputs using Strict priority, RoundRobin, Fair proportional budgets, or WeightedRandom. A recorded **Publishing Queue Set** sends a single publication to several destinations. Use All for all-destination acceptance or Partial to accept ready destinations and retry rejected routes by publication ID. [Source selection](https://github.com/smangano/angaria/blob/v1.0.0/docs/source-selection-contract.md) · [Publishing](https://github.com/smangano/angaria/blob/v1.0.0/docs/publishing-contract.md)

## Delivery and storage

| Profile | Storage and delivery |
| --- | --- |
| Bounded recorded | A producer-owned log retains accepted messages under configured byte and record limits. Use fixed or segmented storage, and select reliable delivery from the log or allowed loss with explicit delivery gaps. |
| Disk-limited recorded | Segments can grow as disk allows while active mappings and live Queue credit remain bounded. The supported profile uses reliable direct Queues with acknowledgment None. An eligible producer can explicitly reclaim consumed history. |
| Ephemeral | A direct Queue keeps live payloads in bounded shared-memory slots. It uses a dedicated one-input Source with Strict selection, Spin waiting, and acknowledgment None. Its payloads have no replay history. |

[Native policy matrix](https://github.com/smangano/angaria/blob/v1.0.0/docs/milestones/milestone-10-native-qualification.md#messaging-policies) · [Producer log and retention](https://github.com/smangano/angaria/blob/v1.0.0/docs/producer-log.md) · [Ephemeral lifecycle](https://github.com/smangano/angaria/blob/v1.0.0/docs/ephemeral-queue.md)

**Transport credit** is room for another accepted message. **Processing acknowledgment** records completion of application work. In Required mode, a recorded Source holds one active delivery token across its inputs. In None mode, receive returns a borrowed message view. Use cancelable receive for shutdown and a bounded producer wait for credit on supported reliable direct Queues. Spin waits are available on Linux and macOS. Linux also supports EventFd notifications for qualified recorded profiles. [Receive and processing progress](https://github.com/smangano/angaria/blob/v1.0.0/docs/public-runtime-admission.md#receiving-and-processing-progress) · [Endpoint waits](https://github.com/smangano/angaria/blob/v1.0.0/docs/endpoint-waits.md)

## Message representations

Use a fixed Binary schema for typed Fields such as scalars, arrays, tuples, and repeating groups. Use a bounded byte schema when the application already has encoded data. OpaqueBytes, FIX TagValue, and Simple Binary Encoding (SBE) labels preserve the exact payload length and bytes. The application handles FIX and SBE encoding and interpretation. Typed values can be serialized as JSON, XML, CSV, or plain text. [Payload profiles](https://github.com/smangano/angaria/blob/v1.0.0/docs/bounded-byte-payloads.md) · [FIX and SBE](https://github.com/smangano/angaria/blob/v1.0.0/docs/labeled-payloads.md) · [Text serialization](https://github.com/smangano/angaria/blob/v1.0.0/docs/serialization.md)
