A single instance of Solace PubSub+ Event Broker can support multiple Message VPNs. Appliances support upto 500 VPNs.

Config command stores the name of the default VPN, as well as the broker connection details in the configuration file, so that subsequent commands don't need to specify those.

The configuration is stored in _~/.splus.cfg_

```splus % python splus.py config --help
Usage: splus.py config [OPTIONS]

Options:
  --default-vpn TEXT      [default: default]
  --broker-url TEXT       [default: http://localhost:8080]
  --broker-username TEXT  [required]
  --broker-password TEXT  [required]
  --help                  Show this message and exit.
```

Note that all the other _SPLUS_ commands support these options, so you can override the vpn, url etc using these options.


