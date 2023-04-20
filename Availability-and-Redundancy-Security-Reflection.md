# Problem 1

Because of the complex nature of the architecture of the network, I have reused passwords on a few devices. This is a large security risk as if one password can be compromised, then an attacker would have access to a number of sensitive systems. Additionally, it indicates that the password in use might not be as secure as it could be, as it is memorable enough to be used across multiple systems.

### Solution

A good solution here is to use a password manager. Many password managers today include a utility that can generate passwords based on a set of criteria, meaning that unique, very strong passwords can become a norm within an enterprise network. It would make sense for this kind of environment to have a password manager running on a server to reduce the risk of passwords being leaked on the internet. One solution for this is [Passbolt](https://www.passbolt.com/), which is an open-source project that can be self-hosted.

# Problem 2

The VyOS firewalls do not actually have any firewall rules in place. This allows for most devices to communicate with each other freely, over any number of ports. An attacker could potentially use this fact to move laterally within the network.

### Solution

Simply put, some firewall rules need to be instated. Creating rules that default to denying all traffic unless otherwise specified creates a situation where only essential or permitted network communications can get through the firewall, meaning the attack surface of the network becomes limited from any angle. A great example of a firewall rule would be denying all traffic to the web servers except for traffic over ports 80 and 443.

# Problem 3

The network currently does not have any sort of SEIM or logging system in place. This means that threats that are not explicitly mitigated may go unnoticed for long periods or indefinitely.

### Solution

The solution to this problem is the antithesis of the problem itself. Implementing a SEIM or logging system would ensure that any suspicious events are flagged, ensuring that they can be reviewed by a system administrator and the network remains adaptable to threats. Additionally, the network health can usually be monitored from these SEIMs/logging systems, meaning that uptime can be maximized and any problems can be caught immediately.