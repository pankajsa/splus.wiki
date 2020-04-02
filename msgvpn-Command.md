# Manage Individual Message VPN
```
% ./splus msgvpn 
Usage: splus msgvpn [OPTIONS] COMMAND [ARGS]...

  Manage the Message VPNs

Options:
  --help  Show this message and exit.

Commands:
  create  Create a new Message VPN
  list    List all the Message VPNs on Solace PubSub+ Broker
  remove  Remove an existing Message VPN
  show    Show details of an existing Message VPN
  update  Update an existing Message VPN
```

## Creating a VPN
Typically the first thing you will need to do is create a new Message VPN. There are a huge number of parameters that can be tweaked while creating or updating a VPN. Most of the parameters have a sensible default and at the very basic you can use the below command to create a VPN

```
splus msgvpn create vpn1
```

Execute [splus msgvpn create --help](https://github.com/pankajsa/splus/wiki/options---msgvpn-create) to see a help page with all the possible options


### VPN Created with maximum 100 MB of message spool and but keeping it disabled
```
 --max-spool INTEGER             Maximum message spool usage, in megabytes
                                  (MB)  [default: 0]
 --enable / --no-enable          Enable or disable the Message VPN  [default:
                                  True]
```
```
splus msgvpn create vpn2 --max-spool 100 --no-enable
```