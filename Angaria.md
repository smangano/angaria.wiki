> **Historical design notes.** This page preserves the original design discussion. For current APIs, formats, and delivery policies, see [Architecture in Angaria 1.0.0](https://github.com/smangano/angaria/wiki/Architecture) and the [release API reference](https://github.com/smangano/angaria/blob/v1.0.0/docs/api.md).

# Overview
Angaria is an inter-process messaging framework. The name is inspired by the Persian imperial courier system (Achaemenid Empire) famous for reliability. 
* _Tasks_ (either processes or threads) communicate by sending and receiving messages. Every Task has a unique _Task ID_ (TID).
* Tasks enqueue messages to a named _queue_.
* Tasks dequeue messages from named _queue sets_.
* A queue set groups queues together so they can be acted on as a group. There are two types: 
  * Source Queue Set
  * Publishing Queue Set
* A _source queue set_ contains one or more queues and assigns each queue a priority. 
* A source queue set has a dequeue policy which defines how a queue is chosen based on priority.
  * _strict policy_ - higher priority queues with messages are always favored over lower priority queues. Equal priority queues are handled round robin.
  * _fair policy_ - each queue gets a budget proportional to its priority. Higher priority queues with available messages are chosen until their budget is exceeded. Then lower priority queues get a turn.
  * _random weighted selection_ - queues are selected randomly with uniform distribution proportional to priority.
* A _publishing queue set_ contains one or more queues that receive the same message that is written to the queue set. It is a mechanism for publishing messages to multiple listening tasks. 
* Angaria messages are backed by a memory mapped file. All messages are persisted to this file. The file can be browsed using tools.
* Angaria uses a _Message Registry_ to store meta data about messages. The registry is persisted to the file. The registry stores:
  * Endian Indicator
  * Create Date 
  * Angoria Version Number
  * User Version Number
  * Message meta data
    * Message Name
    * Message Type 
    * Message Version
    * Num Fields Max
    * Message Doc String
  * Field meta data
    * Field name
    * Field type 
    * Field size (or max size for var length to a max)
    * Array indication 
  * The ordered list of field types that compose a message type
  * Message meta data associates message names, message classifications, versioning, and documentation
  * Field meta data associates type info, min and max values (optional), enumerated values (optional), regex patterns (optional) and units of measure (optional).
  * Messages contain a header and a sequence of fields. 
  * Angaria users can reserve a symbol table and fields can be symbol references. Symbols must be 64 chars or less. 
  * Angaria keeps a string pool whose size is species by user. Fields can reference strings in this pool. Strings are UTF8 and arbitrary length subject to pool limits. 
 
# The Registry 
The registry is what makes Angaria really stand out. It is a central shared repository of meta data stored in the shared memory and mapped to the start of Angaria message log files. The registry is central for tools which inspect log files as well as a point in time record of the life cycle of an Angaria application consisting of many cooperating and communicating tasks. 

## Types
* LCT - Log create time. time_t + uint64_t nanoseconds
* LCTOFF - uint_64t nano second offset from LCT
* TID - Task ID uint16_t 
* QID - Queue ID uint16_t 
* QSID - Queue Set ID uint16_t
* MSGTYPE - user defined enumeration based on uint16_t 
* FLDTYPE 24 bits effective. 32 Bits actual. High order byte set to a constant 0xEE 

* FLDBASE `enum { BASE_NONE, BASE_CHAR, BASE_BYTE, BASE_INT16, BASE_UINT16, BASE_INT32, BASE_UINT32, BASE_INT64, BASE_UINT64, 
                 BASE_FLOAT32, BASE_FLOAT64, BASE_DATE, BASE_TIMESTAMP, 
                 BASE_YEARS, BASE_MONTHS, BASE_DAYS, BASE_HOURS, BASE_MINS, BASE_SECS, BASE_MILLISECS, BASE_MICROSECS, BASE_NANOSECS,
                 BASE_CHARS, BASE_BYTES, BASE_SYMBOL, BASE_STRING }`

* VARCHAR uint16_t length + UTF8 characters 

## Global Meta Data
1. The Angaria Version Number (major.minor.build) 
1. The Application Version (User Defined and up to 128 bytes)
1. The Log Create Timestamp (LCT) YYYYMMDD-HHMMSS.nnnnnnnnn
1. The user id of the log creator 
1. The task id of the log creator 

## Task Meta Data 
1. Task ID (uint16_t)
1. Task Name (128 chars including null terminator)
1. Initial Task Creation Time (LCTOFF)
1. Last Task Creation Time - for restarts. (LCTOFF)
1. Last Task PID (uint64_t)
1. Number of Restarts (uint16_t)
1. Task Description (VARCHAR)

## Queue Meta Data
1. Queue ID (QID)
1. Queue Name (128 chars including null terminator)
1. Created By Task ID (TID)
1. Owned By QSET ID (QSID)
1. Create Time (LCTOFF)
1. Max Messages (uint64_t) 0 if unbounded policy used
1. Queue Description (VARCHAR) 

## Queue Set Meta Data
1. Queue Set ID (QSID) 
1. Queue Set Name (128 chars including null terminator)
1. Queue Set Type (QSET_SOURCE or QSET_PUBLISHER)
1. Membership - array of QID size MAX_QUEUES_PER_SET 
1. Priority - array of uint8_t size  MAX_QUEUES_PER_SET (unused by QSET_PUBLISHER)
1. Create Time (LCTOFF)
1. Created By Task ID (TID)
1. Owned by Task ID (TID) - Allowed to read/publish 
1. Queue Description (VARCHAR)

## Message Meta Data
1. Message Type
1. Message Name 
1. Message Version
1. Create Time
1. Create Task ID 
1. Message Description (VARCHAR)

## Message Definition Meta Data
1. Message Type
1. FieldCount
1. FLDTYPE [] (Variable length array of FLDTYPE


## Field Meta Data 
1. Field Type (FLDTYPE)
1. Field Name 
1. Field Size
1. Field Description (VARCHAR)

# Policies 
Angarai uses policies to tune it's behavior to provide various tradeoffs rather than forcing specific implementation decisions on users.
## File Mapping Policies
File mapping policies define how queues and their messages are mapped to the filesystem for persistence and replay purposes. 

### Two Plane Mapping
A policy that uses fixed length queues as ring buffers where oldest messages are overwritten. The ring buffers (plane 1) contain message offsets to the actual data which is append only (plane 2). This policy is lock free.

### Segmented Mapping
A policy that supports unbounded queues but requires occasional locking when allocating extra space for queues. Still one can tune allocation size to trade off reduced locks vs wasted space. 

## Synchronization Policies
Synchronization policies trade-off latency and cpu utilization for readers. 

### Spinning Consumer
A spinning consumer policy means a consumer will spin on a queue set until a queue has an available message.

### Event FD Consumer
A event fd policy means a consumer will poll an event fd until its queue set has an available message. 

# Classes
## Registry 
A Registry is kept in shared memory and accessible by all processes that use Angaria. The registry stores meta data about tasks, messages and fields. 

### RegistryTask
```
struct RegistryTask
{
TID taskID ;
char taskName[NAMELEN] ; 
LCTOFF createTime ;
LCTOFF  lastCreateTime ;
PID lastPID;
uint16_t restartCount ;
VARCHAR doc ;
} ;
```
### RegistryQueue
```
struct RegistryQueue
{
QID queueID ;
char taskName[NAMELEN] ; 
TID createdByTask ;
QSID ownedByQueueSet ;
LCTOFF createTime ;
uint64_t maxMessageSize ;
VARCHAR doc ;
};
```
### RegistryQueueSet
```
struct RegistryQueueSet
{
QSID queueSetID ;
char queueSetName[NAMELEN] ;
QSET_TYPE queueSetType;
QID membership[MAX_QUEUES_PER_SET];
uint8_t priority[MAX_QUEUES_PER_SET] ;
LCTOFF createTime;
TID createdByTask;
TID ownedByTask; 
VARCHAR doc;
};
```

### RegistryMessage
```
struct RegistryMessage
{
MSGTYPE msgType ;
char msgName[NAMELEN] ;
LCTOFF createTime ;
uint32_t msgVersion; 
TID createTaskID; 
VARCHAR doc ;
} ;
```

### RegistryMessageDef
```
struct RegistryMessageDef
{
MSGTYPE msgType ;
uint16_t fieldCount ;
FLDTYPE filelds[]
}
```

### RegistryField
```
struct RegistryField
{
FLDTYPE flytype ;
char fieldName [NAMELEN]
size_t fldSize ;
FLDBASE fldBaseType ;
VARCHAR doc ;
};
```

### Registry

```
class Registry
{


private:
mutex _lock ;
uint16_t majorVer ;
uint16_t minorVer ;
uint32_t buildNum ;
char appVersion[128] ;
Timestamp createTimestamp ;
char userID[128] ;
TID createTask ;
//Note: do not take this literally. The actual data structures are specified in registry.h 
flatmap<TID, RegistryTask::Ptr> tasks ;
flatmap<TASKNAME, TID> taskIndex ;
flatmap<QID, RegistryQueue::Ptr> queues ;
flatmap<QNAME, QID> queueIndex ;
flatmap<QSID, RegistryQueueSet::Ptr> queueSets ;
flatmap<QSNAME, QSID> queueSetIndex ;
flatmap<MSGTYPE, RegistryMessage::Ptr> messages ;
flatmap<MSGNAME, MSGTYPE> messageIndex ;
flatmap<MSGTYPE, RegistryMessageDef::Ptr> messageDefs ;
unordered_map<FLDTYPE, RegistryField::Ptr> fields ;
unordered_map<FLDNAME, FLDTYPE> fieldIndex ;
} ;
```

## Message
A message contains a MessageHeader and a sequence of Fields. Messages can be serialized into a binary stream to be sent over a Queue but also can be serialized in other formats like CSV, JSON, etc. 

## MessageHeader 
Every message contains a header with the following fields:
* Sequence Number
* MsgType
* PayloadType - BINARY, JSON, XML, CSV, TEXT
* Size - number of bytes in payload
* Enqueue Task ID 
* Dequeue Task ID
* Enqueue Timestamp (nanosecond UTC offset from midnight of date of log creation)
* Dequeue Timestamp (same convention as Enqueue)
* User Flags (32 Bits)

## Fields
A field is a unit of data used by messages. 
### Boolean Fields
False (0) and True (1) values. 

### Bit Fields
8, 16, 32, 64, 128 and 256 bits values.

### Integer Fields
Signed: 8, 16, 32, 64 bit values.
Unsigned: 8, 16, 32, 64 bit values.
Common C integer math operations including shift.

### Floating Point Fields
Single and Double precision floating point.
Common C floating point math operations.

### Character String Fields
Fixed length ASCII character sequences

### Enumerator Fields
Fields based on user defined enums

### Date Fields
YYYYMMDD, YYYYMM, YYYY, MMDD 

### Time Fields
12hr HH:MM::SS AM/PM TZ
24hr HH:MM:SS TZ
24HR HH:MM:SS UTC 

### DateTime Fields
YYYYMMDD HH:MM:SS TZ
YYYYMMDD HH:MM:SS UTC

### Timestamp Fields
YYYYMMDD HH:MM:SS.nnnnnnnnn TZ
YYYYMMDD HH:MM:SS.nnnnnnnnn UTC

### Duration Fields
nanosecs, microseconds, milliseconds, seconds, minutes, hours

### Sequence Number Fields
Deterministic counter

### GUID Fields
Globally Unique ID

### Array Fields
Fixed size arrays of  homogeneous field

### Tuple Fields
Fixed sized sequence of heterogeneous fields

### Repeating Groups 
Variable sized array of structures (named sequences of fields) 


