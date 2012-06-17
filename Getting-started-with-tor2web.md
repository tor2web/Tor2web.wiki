# Intro


# Requirements
TODO (describe the requirement to setup a node)
* Domain Name
* DNS Servers
* Wildcard digital certificate
* Debian Linux Server with Public IP address

# Architectures
Describe different way to implement Tor2web architectures.

### One domain, one node
TODO (simpler situation)

### One domain, many nodes
TODO (describe the DNS roundrobin and issues with manual maintenance, coordination of blacklists)

### Many domains, many nodes
TODO: This is the basis of future implementation of a distributed tor2web

# Installing Tor2web
TODO: describe how to install Tor2web

### Rebuild Tor (Tor2web mode &)
In order to improve tor2web performance and fix certain specific tor2web issues it's important to rebuild tor.
Note that the built Tor client cannot be used for anything else other than Tor2web.

This build procedure expect to work on an debian or ubuntu system and it's based on standard howto https://www.torproject.org/docs/debian on section "Building Tor from Source".

> vim /etc/apt/sources.list



TODO: Describe how to rebuild Tor with tor2web mode

