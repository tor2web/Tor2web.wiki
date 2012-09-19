# Tor2Web 3.0 Documentation

### Introduction

Tor2Web is part of a larger project ([GlobaLeaks documentation](https://github.com/globaleaks/GlobaLeaks/wiki/)), and is a crucial point in an architectural design aimed to make Tor hidden service easily reachable for all internet users, even if they have not Tor installed. 

Tor2web is a web proxy software that let you access from the internet Tor Hidden Services under the domain *.tor2web.org (or other you make configure) rather than by using .onion, reachable only from within Tor Darknet.
Take a look [reference site](http://tor2web.org) or [wiki](http://wiki.tor2web.org) for more general information, here follow the technical documentation.

### Tor2web - adopters section

A Tor2web adopters need a Linux server.

* [[Getting started with Tor2web]]: How to install a Tor2web node
* [[Configuring Tor2web]]_: How to configure a Tor2web node
* [[Maintaining a Tor2web node]] - How to maintain and keep running a Tor2web node
* [[Getting standard with Development of Tor2web]] - How to develop and further improve Tor2web

### Tor2web - Tor HS owner section

A Tor Hidden Service owner exposing it's website over TorHS.

* [[Blocking_Access_from_tor2web]]: How to block access from user coming from Tor2web

### Code organization - developer section

A developer approaching in Tor2Web-3.0, need to be skilled in Python 2.7, having a good knowledge of web communication, Tor networking and Twisted framework.

* [[Code Structure]] is the page containing all the python files of the project, and explain their general function.
* [[Code styling guidelines]]: how to write python code aligned with our standards
* [[Setting up development environment]]: short explanation of the prerequisite, how setup a test proxy
* [[Technology selection]]: description, motivation and documentation behind the framework, languages and third party software used by Tor2Web.