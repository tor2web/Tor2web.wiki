# Intro
This guide will provide you the basic procedure to startup
# Requirements
The requirements to setup a Tor2web 3.0 node are as follow:
* A Domain Name (you can use your own)
* DNS Servers
* Wildcard digital certificate
* Debian Linux Server 
* Public IP address with available free TCP port 80 and 443
# Architectures
Describe different way to implement Tor2web architectures.
### One domain/certificate, one node
This is the simpler situation and it was the very early model of Tor2web 1.0 based on Apache+Privoxy hack.

It is not used anymore, but in future (with implementation of https://github.com/globaleaks/Tor2web-3.0/issues/33 and https://github.com/globaleaks/Tor2web-3.0/issues/24 ) it may have a revival due to the reduced constraint in running it even without a wildcard certificate.
### One domain/certificate, many nodes
The first and early Tor2web architecture is distributed on the basis of DNS.
It means that there is one domain, one wildcard digital certificates shared among trusted people.

This architecture is the one used today, but it cannot have scalability for several reasons:
* One DNS takedown would takedown the overall network
* There is only one person managing the DNS
* There is only one digital certificate with all the issues related to sharing private key only with trusted persons

However it's the early model of Tor2web and the most simple.
### Many domain, one/many nodes
This architectural model it's still not implemented within Tor2web software but it represent the future evolution of the system.

With this architecture there are many Tor2web administrators using multiple domains, multiple servers and multiple digital certificates. 
All the cluster of servers around a domain/certificate couple, are aware of the other clusters and distribute the load across various networks.
This is the future of Tor2web, now in research, described on https://github.com/globaleaks/Tor2web-3.0/issues/24 

# Operating system
**TODO**: Notes on installation of operating systems, which packages starting from basic ubuntu/debian installation.
# Install Preliminary Utilities
<pre><code>
mkdir ~/tor2web-buildenv
cd ~/tor2web-buildenv

apt-get update && apt-get upgrade
apt-get install vim git python-dev python-setuptools
# Install Tor
## Build Tor with Tor2web mode and and some patches
In order to improve Tor2web performance and fix certain specific Tor2web issues it's important to rebuild tor.
Note that the built Tor client cannot be used for anything else other than Tor2web.

This build procedure expect to work on an debian or ubuntu system and it's based on standard howto https://www.torproject.org/docs/debian on section "Building Tor from Source".
<pre><code>
vim /etc/apt/sources.list
        deb http://deb.torproject.org/torproject.org +DISTRIBUTION+ main
        deb-src http://deb.torproject.org/torproject.org +DISTRIBUTION+ main
        deb-src http://deb.torproject.org/torproject.org experimental-+DISTRIBUTION+ main
</code></pre>
Apply vim regexp to substitute your distribution (in this example ubuntu precise):
<pre><code>
:%s/\+DISTRIBUTION+/precise/g  
</code></pre>
Now setup tor's apt source pgp keys and download tor's sources
<pre><code>
mkdir ~/tor2web-buildenv/debian-packages
cd ~/tor2web-buildenv/debian-packages
gpg --keyserver keys.gnupg.net --recv 886DDD89
gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | sudo apt-key add -
apt-get install deb.torproject.org-keyring
apt-get update
apt-get install build-essential fakeroot devscripts
apt-get build-dep tor
apt-get source tor
cd tor-*
</code></pre>
Now we enable Tor2web mode build-time required flags:
<pre><code>
vim debian/rules
</code></pre>
Change:
<pre><code>
    ./configure \
            $(confflags) \
            --prefix=/usr \
            --mandir=\$${prefix}/share/man \
            --infodir=\$${prefix}/share/info \
            --localstatedir=/var \
            --sysconfdir=/etc \
            --disable-silent-rules
</code></pre>
To:
<pre><code>
    ./configure \
            $(confflags) \
            --prefix=/usr \
            --mandir=\$${prefix}/share/man \
            --infodir=\$${prefix}/share/info \
            --localstatedir=/var \
            --sysconfdir=/etc \
            --disable-silent-rules \
            --enable-tor2web-mode
</code></pre>
Now apply patch for fixing the issues described on https://github.com/globaleaks/Tor2web-3.0/issues/31
<pre><code>
wget -O patch_hs.patch 'https://gitweb.torproject.org/user/art/tor.git/patch/f6d3dc3d9e0e70f2c553ce254b49630bd98910e9?hp=ca525db02dbb026bda4305881476dada754c3ca3'
> patch -p1 < patch_hs.patch
</code></pre>
Apply manually a small patch to pass make check-TESTS of debian built (TODO: fix test.c error):
<pre><code>
vim src/or/config.c
</code></pre>
Change:
<pre><code>
   ``V(Tor2webMode,                 BOOL,     "0"),``
</code></pre>
To:
<pre><code>
   ``V(Tor2webMode,                 BOOL,     "1"),``
</code></pre>
Now build the modified Tor
<pre><code>
debuild -rfakeroot -uc -us
cd ..
sudo dpkg -i tor_*.deb
</code></pre>
Et voilà, tor it's now ready for Tor2web.
# Install Tor2web
To install Tor2web we must before install it's own requirements.
## Install Twisted 12
Proper package for the target OS may exist, anyway we recommend to install the up-to-date version manually.
<pre><code>
cd ~/tor2web-buildenv
wget http://twistedmatrix.com/Releases/Twisted/12.1/Twisted-12.1.0.tar.bz2
tar xjvf Twisted-12.1.0.tar.bz2
cd Twisted-12.1.0
easy_install zope.interface PyOpenSSL
python setup.py install
</code></pre>
## Install Tor2web
* create a tor2web user and group on the target OS
<pre><code>
useradd -U -s /sbin/nologin -d /home/tor2web/ -m tor2web
</code></pre>
* download the up-to-date tor2web software
<pre><code>
cd /home/tor2web
git clone https://github.com/globaleaks/Tor2web-3.0.git
useradd -U -s /sbin/nologin -d /home/tor2web/ -m tor2web
cd /home/tor2web/
git clone https://github.com/globaleaks/Tor2web-3.0.git
cp Tor2web-3.0/contrib/debian/tor2web.init /etc/init.d/tor2web
chmod 755 /etc/init.d/tor2web
update-rc.d tor2web defaults
</code></pre>
* install the proper tor2web init script (actually only debian/ubuntu one exists)
<pre><code>
cp Tor2web-3.0/contrib/debian/tor2web.init /etc/init.d/tor2web
chmod 755 /etc/init.d/tor2web
update-rc.d tor2web defaults
</code></pre>
* create and configure tor2web ssl certificates and keys inside Tor2web-3.0/certs
As a quick example to create self-signed ones, you can use the following commands:
<pre><code>
TODO: openssl command line list
</code></pre>
* create DH seed file (required for PFS enabled DHE SSL ciphers)
<pre><code>
openssl dhparam -out certs/tor2web.dh 1024
</code></pre>
* configure the tor2web options inside Tor2web/tor2web.conf starting from example
<pre><code>
cp Tor2web-3.0/tor2web.conf.example Tor2web-3.0/tor2web.conf
vi Tor2web-3.0/tor2web.conf
</code></pre>
* create empty access.log and debug.log files with user permissions to permit log rotation
<pre><code>
touch Tor2web-3.0/logs/debug.log Tor2web-3.0/logs/access.log 
chown tor2web:tor2web Tor2web-3.0/logs/debug.log Tor2web-3.0/logs/access.log
</code></pre>
* start tor2web
<pre><code>
/etc/init.d/tor2web start
</code></pre>
* check that tor2web started
<pre><code>
/etc/init.d/tor2web status
netstat -natp | grep -e LISTEN | grep -e ':80' -e ':443'
</code></pre>
Now that tor2web is running, please follow the configuration guide available here https://github.com/globaleaks/Tor2web-3.0/wiki/Configuring-tor2web