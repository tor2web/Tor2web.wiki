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

``
deb-src http://deb.torproject.org/torproject.org <DISTRIBUTION> main

deb-src http://deb.torproject.org/torproject.org <DISTRIBUTION> main

deb-src http://deb.torproject.org/torproject.org experimental-<DISTRIBUTION> main
``

> :.,$s/<DISTRIBUTION>/oneiric

Now setup tor's apt source pgp keys and download tor's sources

> gpg --keyserver keys.gnupg.net --recv 886DDD89

> gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | sudo apt-key add -

> apt-get install deb.torproject.org-keyring

> apt-get update

> apt-get install build-essential fakeroot devscripts

> apt-get build-dep tor

> mkdir ~/debian-packages; cd ~/debian-packages

> apt-get source tor

> cd tor-*

Now we enable Tor2web mode build-time required flags:
> vim debian/rules

Change

        ./configure \

                $(confflags) \

                --prefix=/usr \

                --mandir=\$${prefix}/share/man \

                --infodir=\$${prefix}/share/info \

                --localstatedir=/var \

                --sysconfdir=/etc


To

        ./configure \

                $(confflags) \

                --prefix=/usr \

                --mandir=\$${prefix}/share/man \

                --infodir=\$${prefix}/share/info \

                --localstatedir=/var \

                --sysconfdir=/etc \

                --enable-tor2web-mode

Now apply patch for fixing the issues described on https://github.com/globaleaks/Tor2web-3.0/issues/31

> wget -O patch_hs.patch 'https://gitweb.torproject.org/user/art/tor.git/patch/f6d3dc3d9e0e70f2c553ce254b49630bd98910e9?hp=ca525db02dbb026bda4305881476dada754c3ca3'

> patch -p1 < patch_hs.patch

Apply manually a small patch to pass make check-TESTS of debian built (TODO: fix test.c error):
> vim src/or/config.c

Change:

``V(Tor2webMode,                 BOOL,     "0"),``

To:

``V(Tor2webMode,                 BOOL,     "1"),``

Now build the modified Tor

> debuild -rfakeroot -uc -us

> cd ..

> sudo dpkg -i tor_*.deb

Et voilà, tor it's now ready for Tor2web.
