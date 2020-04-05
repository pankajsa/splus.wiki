# Manage Client-Profile in a VPN

```
% splus clientprofile --help                           
Usage: splus clientprofile [OPTIONS] COMMAND [ARGS]...

  Manage the Client Profiles in a Message VPN

Options:
  --help  Show this message and exit.

Commands:
  create  Create a new client profile
  list    List all the client profiles in a Message VPN
  remove  Remove a client profile
  show    Show the properties of a client profile
  update  Update a existing client profile

```

## Create a new client-profile
You can create a new client-profile for the VPN with reasonable defaults using the following
```
% splus clientprofile create --help

% splus.py clientprofile create cp1


```

Click [here](https://github.com/pankajsa/splus/wiki/options-clientprofile) to see the various options available while creating a new client-profile

## Update an existing client-profile
```
% splus clientprofile update --help

% splus.py clientprofile update  cp1 --enable-eliding --eliding-delay 1

```
Click [here](https://github.com/pankajsa/splus/wiki/options-clientprofile) to see the various options available while updating a client-profile

