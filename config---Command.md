A single instance of Solace PubSub+ Event Broker can support multiple Message VPNs. Appliances support upto 500 VPNs.

Config command stores the name of the default VPN, as well as the broker connection details in the configuration file, so that subsequent commands don't need to specify those.

The configuration is stored in _~/.splus.cfg_

```
splus % ./splus config --help
Usage: splus config [OPTIONS]

  Configure the defaults for the SDK. These defaults will be used for all
  the other commands, unless overridden using the appropriate command line
  options

Options:
  --broker-url TEXT       [default: http://localhost:8080]
  --broker-username TEXT  [required]
  --broker-password TEXT  [required]
  --default-vpn TEXT      Name of the Message VPN that will be used for all
                          subsequent commands, unless its over-ridden by "--
                          default-vpn" in the other commands  [default:
                          default]
  --help                  Show this message and exit.
```

Note that all the other _SPLUS_ commands support these options, so you can override the vpn, url etc using these options.


