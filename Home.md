# Solace PubSub+ SDK
Solace PubSub+ SDK (**_splus_**) is an SDK kit that allows the management of Solace PubSub+ Brokers. Along with the CLI available within the broker, SEMP APIs, Web Admin and SolAdmin this is one more way of administrating the broker.

While there are already so many ways of managing the broker, the motivation for this project is

* simple way to integrate with CI/CD scripts
* reasonable defaults for easing the administration activities, especially for those new to PubSub+
* recipes for allowing use case based based administration
* allow advanced customization through scripts
* central tool to manage multiple brokers
* event mesh management
* align with the sdk cli approach used by modern solution including AWS, GCloud etc

# Commands

* [config - Configure defaults for the SDK ](https://github.com/pankajsa/splus/wiki/CONFIG-Command) 
* [msgvpn - Manage the Message VPNs](https://github.com/pankajsa/splus/wiki/msgvpn-Command)
* [queue - Manage the queues in a VPN](https://github.com/pankajsa/splus/wiki/queue-Command)
* [aclprofile - Manage the ACL Profiles in a VPN](https://github.com/pankajsa/splus/wiki/aclprofile-Command)
* [clientprofile - Manage Client Profiles in a VPN](https://github.com/pankajsa/splus/wiki/clientprofile-Command)