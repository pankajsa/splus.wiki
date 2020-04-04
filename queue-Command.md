# Manage Queues in a Message VPN
```
% splus queue --help
Usage: splus queue [OPTIONS] COMMAND [ARGS]...

  Manage the queues in the Message VPN, which is configured as the default

Options:
  --help  Show this message and exit.

Commands:
  create  Create a new queue
  list    List all the queues
  remove  Remove an existing queue
  show    Dump the properties of an existing queue
  update  Update the properties of an existing queue
```

## Create a new Queue
```
% splus queue create --help
Usage: splus queue create [OPTIONS] QNAME

  Create a new queue

Options:
  --exclusive / --no-exclusive    Access type for delivering messages
                                  [default: False]
  --ack-propagation / --no-ack-propagation
                                  Propagation of consumer acknowledgements
                                  (ACKs) received on the active replication
                                  Message VPN to the standby replication
                                  Message VPN  [default: True]
  --dmq TEXT                      Dead Message Queue DMQ  [default:
                                  #DEAD_MSG_QUEUE]
  --egress / --no-egress          Allow transmission of messages  [default:
                                  True]
  --ingress / --no-ingress        Allow reception of messages  [default: True]
  --max-bind INTEGER              Maximum number of consumer flows that can
                                  bind  [default: 10000]
  --max-unacked INTEGER           Maximum number of messages, per flow,
                                  delivered but not acknowledged  [default:
                                  10000]
  --max-msg-size INTEGER          Maximum message size, in bytes  [default:
                                  10000000]
  --max-spool INTEGER             Maximum spool usage, in Megabytes. 0 only
                                  allows spooling of the last message received
                                  and disables quota checking  [default:
                                  6000000]
  --max-redelivery INTEGER        Maximum number of attempts for redelivery of
                                  a message prior to it being discarded or
                                  moved to the DMQ. 0 means to retry forever
                                  [default: 0]
  --ttl INTEGER                   Maximum time, in seconds, a message can stay
                                  in the Queue when respect-ttl is "true". A
                                  message expires when the lesser of the
                                  sender assigned time-to-live (TTL) in the
                                  message and the max-ttl configured for the
                                  queue, is exceeded. A value of 0 disables
                                  expiry  [default: 0]
  --owner TEXT                    Client Username that owns the Queue and has
                                  permission equivalent to "delete"  [default:
                                  ]
  --perm [no|ro|rw|modify|admin]  Permission level for consumers, excluding
                                  the owner  [default: rw]
  --low-priority / --no-low-priority
                                  Control the checking of low priority
                                  messages against the low-priority-msg-limit.
                                  This may only be enabled if reject-on-
                                  discard does not have a value of "never".
                                  [default: False]
  --low-priority-msg-limit INTEGER
                                  The number of messages of any priority
                                  above which low priority messages are not
                                  admitted but higher priority messages are
                                  allowed  [default: 0]
  --reject-on-discard [always|never|when-queue-enabled]
                                  Determines when to return negative
                                  acknowledgements (NACKs) on message discards
                                  [default: when-queue-enabled]
  --respect-priority / --no-respect-priority
                                  When enabled, messages contained in the
                                  Queue are delivered in priority order, from
                                  9 (highest) to 0 (lowest). MQTT queues do
                                  not support enabling message priority
                                  [default: False]
  --respect-ttl / --no-respect-ttl
                                  Respect the time-to-live (TTL) for messages
                                  and expired messages are discarded or moved
                                  to the DMQ  [default: True]
  --default-vpn TEXT              Name of the MsgVPN (default from config
                                  file)
  --broker-url TEXT               MsgVPN URL (default from config file
  --broker-username TEXT          Admin username (default from config file)
  --broker-password TEXT          Admin password (default from config file)
  --help                          Show this message and exit.
```
> If you have used *splus conf command earlier, the connection parameters and the default VPN is stored as the default. These can be overridden using _broker-url, broker-username and broker-password_ options. Most of the commands will fail if the connections is neither pre-configured nor passed on the command line

### Create a new queue with reasonable defaults
Simplest way to create a queue is:
```
 splus queue create myqname1
```

## Update a queue
A queue has several properties that control its behavior. You can update these properties using 
```
splus queue update <qname> --option1 --option2

splus queue update --help 

```
The options for the update are the same as those that are available during [create](https://github.com/pankajsa/splus/wiki/options-queue).

### Update a queue to make it exclusive and disable egress
```
splus queue update myqname1 --exclusive --no-egress
```

## List all the queues in the VPN
```
splus queue list --help

splus queue list
```

## Display the properties of a specific queue in the VPN
```
splus queue show --help

splus queue show myqname1
```

## Remove a queue
```
splus queue remove --help

splus queue remove myqname
```

> @TODO subscription command
