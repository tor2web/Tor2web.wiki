# Tor2web 3.0 Documentation

### Introduction

Tor2web is a web proxy software that let you access Tor Hidden Services from the Internet under the domain *.tor2web.org (or other you make configure) rather than by using .onion, reachable only from within Tor Darknet.
Take a look [reference site](http://tor2web.org) or [wiki](http://wiki.tor2web.org) for more general information, here follow the technical documentation.

Tor2web is part of a larger project ([GlobaLeaks documentation](https://github.com/globaleaks/GlobaLeaks/wiki/)), and is a crucial point in an architectural design aimed to make Tor hidden service easily reachable for all internet users, even if they have not installed Tor. 

Tor2web is released under Free [Affero GPL License](https://github.com/globaleaks/Tor2web-3.0/blob/master/LICENSE).

### Tor2web - adopter section

Tor2web adopters need a Linux server.

* [[Getting started with Tor2web]]: How to install a Tor2web node;
* [[Configuring Tor2web]]: How to configure a Tor2web node;
* [[Maintaining a Tor2web node]] - How to maintain and keep running a Tor2web node.
* [[OpenData]] - OpenData provided by a Tor2web node.
* [[Performance Tuning]] - Experimental Performance Tuning for Tor configuration

### Tor2web - Tor HS owner section

A Tor Hidden Service owner exposing it's website over TorHS.

* [[Blocking Access from Tor2web]]: How to block access from user coming from Tor2web.

### Code organization - developer section

A developer approaching in Tor2web-3.0, needs to be skilled in Python 2.7, having a good knowledge of web communication, Tor networking and Twisted framework.

* [[Code Structure]] is the page containing all the python files of the project, and explain their general function;
* [[Code styling guidelines]]: how to write python code aligned with our standards;
* [[Setting up development environment]]: short explanation of the prerequisite, how setup a test proxy;
* [[Technology selection]]: description, motivation and documentation behind the framework, languages and third party software used by Tor2web.