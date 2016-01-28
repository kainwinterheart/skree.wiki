# Wire protocol

Each packet's first byte is an opcode. Current opcodes are:

## w
Semantics: _who are you?_

Consists only of opcode itself.

Reply is:
```
k // first byte, means that the operation has been successfully completed
hostname length // four bytes, the length of following string
hostname // hostname that is supposed to be used as the identifier of the node
```

## l
Semantics: _list_

Returns the list of known nodes.

Consists only of opcode itself.

Reply is:
```
k // first byte, means that the operation has been successfully completed
count // four bytes, count of records in the list
hostname length // four bytes, the length of following string
hostname // hostname that is supposed to be used as the identifier of the node
port // four (sic!) bytes, the port the node is running on
```

"hostname length", "hostname" and "port" are repeated sequentially for each known node.

## e
Semantics: _event_

Accepts events to be stored in database and processed later.

Opcode is followed by:
```
event name length // four bytes, the length of following string
event name // the name of event, as it is specified in events.yaml
count // four bytes, count of events in current batch
data length // four bytes, the length of following data
data // event data
replication factor // four bytes; if greater than zero - server will try to synchronously replicate events to such amount of different nodes, and only after that will reply to client
```

"data length" and "data" are repeated sequentially for each event.

There are three kinds of reply:
### k
```
k // one byte
```

Operation has been successfully completed. If replication factor was zero - it means that the server has saved the data to its internal storage. If replication factor was greater than zero - it additionally means that not less than requested amount of different nodes have received and saved the data to their internal storages.

### a
```
a // one byte
```

Could appear only if replication factor is greater than zero. Means that the data was successfully saved by current server to its internal storage, but there was not enough different nodes to replicate the data to.

### f
```
f // one byte
```

Operation has failed.

## r
Semantics: _replication_

Internal packet. It is used to replicate data from one node to another.

Opcode is followed by:
```
hostname length // four bytes, the length of following string
hostname // hostname that is supposed to be used as the identifier of the node
port // four (sic!) bytes, the port the node is running on; come to thing about it, I don't known why hostname and port are here
event name length // four bytes, the length of following string
event name // the name of event, as it is specified in events.yaml
records count // four bytes, count of events in current batch
record id // eight bytes, id of this record at the master
record length // four bytes, the length of following data
record // record data
peers count // four bytes, count of peers that these records were already successfully replicated to
peer hostname length // four bytes, the length of following string
peer hostname // hostname that is supposed to be used as the identifier of the peer
peer port // four (sic!) bytes, the port the peer is running on
```

"record id", "record length" and "record" are repeated sequentially for each record.

"peer hostname length", "peer hostname" and "peer port" are repeated sequentially for each peer.

There are two kinds of reply:
### k
```
k // one byte
```

Data has been successfully saved.

### f
```
f // one byte
```

Data could not be saved.

## c
Semantics: _check_

Internal packet. Checks if the record has been processed.

Opcode is followed by:
```
event name length // four bytes, the length of following string
event name // the name of event, as it is specified in events.yaml
record id // eight bytes, id of the record at the node being queried
record length // four bytes, the length of following data
record // record data
```

There are two kinds of reply:
### k
```
k // one byte
```

Record has been successfully processed, or is still in queue.

### f
```
f // one byte
```

Record has been worked on for too long, or is still present in DB, but is unreachable.

## i
Semantics: _I will do this myself!_

Internal packet. Request of approval for the record to be processed by the node this record has been replicated to.

Opcode is followed by:
```
peer id length // four bytes, the length of following string
peer id // id (a string like "hostname:port") of a peer that was the master for the record
event name length // four bytes, the length of following string
event name // the name of event, as it is specified in events.yaml
record id // eight bytes, id of the record at its master
```

There are two kinds of reply:
### k
```
k // one byte
```

It is OK for requester to process this record by itself.

### f
```
f // one byte
```

It is forbidden for requester to process this record by itself.

## x
Semantics: the cross used to cross out something that is not needed anymore.

Internal packet. Remove the record from internal storage.

Opcode is followed by:
```
peer id length // four bytes, the length of following string
peer id // id (a string like "hostname:port") of a peer that was the master for the record
event name length // four bytes, the length of following string
event name // the name of event, as it is specified in events.yaml
record id // eight bytes, id of the record at its master
```

There is no reply.

## h
Semantics: _hello_.

Internal packet. Used for peer discovery purposes.

Opcode is followed by:
```
hostname length // four bytes, the length of following string
hostname // hostname that is supposed to be used as the identifier of the requester
port // four (sic!) bytes, the port the requester is running on
```

There are two kinds of reply:
### k
```
k // one byte
```

The connection should be kept and used for data exchange between the two nodes.

### f
```
f // one byte
```

The connection should be closed.