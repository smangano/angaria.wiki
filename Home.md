# Overview
Angaria is an inter-process messaging framework. The name is inspired by the Persian imperial courier system (Achaemenid Empire) famous for reliability. 
* _Tasks_ (either processes or threads) communicate by sending and receiving messages. Every Task has a unique _Task ID_ (TID).
* Tasks enqueue messages to a named _queue_.
* Tasks dequeue messages from named _queue sets_.
* A queue set contains one or more queues and assigns each queue a priority. 
* A queue set has a dequeue policy which defines how a queue is chosen based on priority.
  * _strict policy_ - higher priority queues with messages are always favored over lower priority queues. Equal priority queues are handled round robin.
  * _fair policy_ - each queue gets a budget proportional to its priority. Higher priority queues with available messages are chosen until their budget is exceeded. Then lower priority queues get a turn.
  * _random weighted selection_ - queues are selected randomly with uniform distribution proportional to priority.
* Angaria messages are backed by a memory mapped file. All messages are persisted to this file. The file can be browsed using tools.
* Angaria uses a _Message Registry_ to store meta data about messages. The registry is persisted to the file. The registry stores:
  * Message types
  * Field types
  * The ordered list of field types that compose a message type
  * Message meta data associates message names, message classifications, versioning, and documentation
  * Field meta data associates type info, min and max values (optional), enumerated values (optional), regex patterns (optional) and units of measure (optional).
    
