# Manage ACL Profile in a Message VPN

```
% splus aclprofile --help   
Usage: splus aclprofile [OPTIONS] COMMAND [ARGS]...

  Manage the ACL Profiles in a Message VPN

Options:
  --help  Show this message and exit.

Commands:
  create  Create a new ACL Profile
  list    List all the ACL Profiles in the Message VPN
  remove  Remove a ACL Profile
  show    Show the details of an existing ACL Profile
  update  Update a existing ACL Profile
```

## Create a new ACL Profile

```
% splus aclprofile create --help
Usage: splus aclprofile create [OPTIONS] NAME

  Create a new ACL Profile

Options:
  --default-connect / --no-default-connect
                                  The default connect action to take when a
                                  client connects to the Message VPN
                                  [default: True]
  --default-publish / --no-default-publish
                                  The default publish action to take when a
                                  client publishes to a topic  [default: True]
  --default-subscribe / --no-default-subscribe
                                  The default subscribe action to take when a
                                  client subscribes to a topic  [default:
                                  True]
  --default-share / --no-default-share
                                  The default connect action to take when a
                                  client subscribes to a share-name  [default:
                                  True]
  --default-vpn TEXT              Name of the MsgVPN (default from config
                                  file)
  --broker-url TEXT               MsgVPN URL (default from config file
  --broker-username TEXT          Admin username (default from config file)
  --broker-password TEXT          Admin password (default from config file)
  --help                          Show this message and exit.
```

## Update an ACL Profile

```
% python splus aclprofile update --help
Usage: splus aclprofile update [OPTIONS] NAME

  Update an existing ACL Profile

Options:
  --default-vpn TEXT              Name of the MsgVPN (default from config
                                  file)
  --broker-url TEXT               MsgVPN URL (default from config file
  --broker-username TEXT          Admin username (default from config file)
  --broker-password TEXT          Admin password (default from config file)
  --default-connect / --no-default-connect
                                  The default connect action to take when a
                                  client connects to the Message VPN
  --default-publish / --no-default-publish
                                  The default publish action to take when a
                                  client publishes to a topic
  --default-subscribe / --no-default-subscribe
                                  The default subscribe action to take when a
                                  client subscribes to a topic
  --default-share / --no-default-share
                                  The default connect action to take when a
                                  client subscribes to a share-name
  --help                          Show this message and exit.
```

### Create an ACL Profile
```
splus aclprofile create acl1
```

### Update an ACL Profile to disable default-subscribe
```
splus aclprofile update acl1 --no-default-subscribe
```

## Display details of a ACL Profile
```
splus aclprofile show acl1
```

## Remove an ACL Profile
```
splus aclprofile remove acl1
```

