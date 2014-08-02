# Tor2web

### Introduction

Tor2web is an HTTP proxy software that enables access to Tor Hidden Services by using a common web browser. 

Tor2web started as a concept by [Aaron Swartz](https://en.wikipedia.org/wiki/Aaron_Swartz) that has been initially implemented as a stateless apache reverse proxy module available on [github](https://github.com/aaronsw/tor2web).

The project is now part of a larger project ([GlobaLeaks documentation](https://github.com/globaleaks/GlobaLeaks/wiki/)), and is a crucial point in an architectural design aimed to make Tor hidden service easily reachable for all internet users, even if they have not installed Tor. 

Tor2web-3.0 is an Open Source software released under Free [Affero GPL License](https://github.com/globaleaks/Tor2web-3.0/blob/master/LICENSE).

For more general information, take a look [reference site](https://www.tor2web.org).

# GlobaLeaks Documentation
The following sections represent GlobaLeaks documentation:

* [[Features]] section provides a description of the features implemented
* [[Research]] section documents the ongoing research
* [[OpenData]] section documents the open data provided by Tor2web 
* [Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki#setup_guide) section provides setup guidelines
* [Software Development](https://github.com/globaleaks/Tor2web-3.0/wiki#software-development) section documents Tor2web Software development
* [Infrastructure](https://github.com/globaleaks/Tor2web-3.0/wiki#infrastructure) section describes our own development architecture
* [Contribute](https://github.com/globaleaks/Tor2web-3.0/wiki#contribute-to-tor2web) section describes how you can contribute to the Tor2web project

### Setup guide

Tor2web adopters need a Linux server.

* [[Installation Guide]]: How to install a Tor2web node;
* [[Configuration Guide]]: How to configure a Tor2web node;
* [Maiteinence](https://github.com/globaleaks/Tor2web-3.0/wiki/Mainteinance) - How to maintain and keep running a Tor2web node.
* [[Advanced Configuration]] - Experimental Performance Tuning for Tor configuration

### Tor2web - Tor HS owner section

A Tor Hidden Service owner exposing it's website over TorHS.

* [[Blocking Access from Tor2web]]: How to block access from user coming from Tor2web.

### Software development

A developer approaching to Tor2web-3.0, needs to be skilled in Python 2.7, having a good knowledge of web communication, Tor networking and Twisted framework.

* [[Code Structure]] is the page containing all the python files of the project, and explain their general function;
* [[Code styling guidelines]]: how to write python code aligned with our standards;
* [[Setting up development environment]]: short explanation of the prerequisite, how setup a test proxy;
* [[Technology selection]]: description, motivation and documentation behind the framework, languages and third party software used by Tor2web.

### Contribute to Tor2web

You can contribute in different way:

#### Donate a Server

You can donate a server to the tor2web network.
A yearly contract for a rented server is welcome.

If some of the community can help in running servers you donate, please advise on the mailing list or on Twitter.

####Run a Server

You can also directly run a server.

We advise that you should introduce yourself to the [tor2web-talk mailing list](http://box549.bluehost.com/mailman/listinfo/tor2web-talk_lists.tor2web.org) before proposing to run a server, as currently the tor2web network is still based on a volunteer community where the trust issue is a must.

#### Hack Code

You can help hack-up the Tor2web 3.0 code by joining a mailing list and introducing yourself. Let's chat on irc to work together!

If you are a Python hacker, we need coding support. We need your help!