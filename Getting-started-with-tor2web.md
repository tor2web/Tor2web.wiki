# Intro

This guide will provide you the basic procedure to startup

# Requirements

The requirements to setup a Tor2web 3.0 node are as follow:
* A Domain Name (you can use your own)
* DNS Servers
* Wildcard digital certificate
* Debian Linux Server 
* Public IP address with available free ports 80 and 443


# Architectures
Describe different way to implement Tor2web architectures.

### One domain, one node
TODO (simpler situation)

### One domain, many nodes
TODO (describe the DNS roundrobin and issues with manual maintenance, coordination of blacklists)

### Many domain, one/many nodes
TODO (describe the DNS roundrobin and issues with manual maintenance, coordination of blacklists)

# Operating system

TODO: Notes on installation of operating systems, which packages starting from basic ubuntu installation.

# Install Tor

## Build Tor with Tor2web mode and and some patches
In order to improve tor2web performance and fix certain specific tor2web issues it's important to rebuild tor.
Note that the built Tor client cannot be used for anything else other than Tor2web.

This build procedure expect to work on an debian or ubuntu system and it's based on standard howto https://www.torproject.org/docs/debian on section "Building Tor from Source".

> vim /etc/apt/sources.list
        deb http://deb.torproject.org/torproject.org <DISTRIBUTION> main
        deb-src http://deb.torproject.org/torproject.org <DISTRIBUTION> main
        deb-src http://deb.torproject.org/torproject.org experimental-<DISTRIBUTION> main

Apply vim regexp to substitute your distribution (in this example ubuntu precise):
> :%s/\<DISTRIBUTION\>/precise/g  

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

# Install Tor2web

To install tor2web we must before install it's own requirements.

## Install Twisted 12
Proper package for the target OS may exist, anyway we recommend to install the up-to-date version manually.

> wget http://twistedmatrix.com/Releases/Twisted/12.1/Twisted-12.1.0.tar.bz2

> tar xjvf Twisted-12.1.0.tar.bz2

> cd Twisted-12.1.0

> python setup.py install

## Install Tor2web

* create a tor2web user and group on the target OS

> useradd -U -s /sbin/nologin -d /home/tor2web/ -m tor2web

* download the up-to-date tor2web software

> cd /home/tor2web

> git clone https://github.com/globaleaks/Tor2web-3.0.git

* install the proper tor2web init script (actually only debian/ubuntu one exists)

> cp Tor2web-3.0/contrib/debian/tor2web.init /etc/init.d/tor2web

> chmod 755 /etc/init.d/tor2web

> update-rc.d tor2web defaults

* create and configure tor2web ssl certificates and keys inside Tor2web-3.0/certs

As a quick example to create self-signed ones, you can use the following commands:
TODO: openssl command line list

* Create DH seed file
openssl dhparam -out certs/tor2web.dh 1024

* configure the tor2web options inside Tor2web/tor2web.conf starting from example

> cp Tor2web-3.0/tor2web.conf.example Tor2web-3.0/tor2web.conf

> vi Tor2web-3.0/tor2web.conf

* create empty access.log and debug.log files with user permissions to permit log rotation

> touch Tor2web-3.0/logs/access.log

> touch Tor2web-3.0/logs/debug.log

> chown tor2web:tor2web Tor2web-3.0/logs/access.log

> chown tor2web:tor2web Tor2web-3.0/logs/debug.log

* start tor2web

> /etc/init.d/tor2web start

* check that tor2web started

> netstat -natp | grep -i tor2web

Now that tor2web is running, please follow the configuration guide available here https://github.com/globaleaks/Tor2web-3.0/wiki/Configuring-tor2web