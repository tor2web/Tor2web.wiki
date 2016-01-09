# Tor2web

### Introduction

Tor2web is an HTTP proxy software that enables access to Tor Hidden Services by mean of common web browsers. 

Tor2web started as a concept by [Aaron Swartz](https://en.wikipedia.org/wiki/Aaron_Swartz) that has been initially implemented as a stateless apache reverse proxy module available on [github](https://github.com/aaronsw/tor2web).

The project is now part of a larger project ([GlobaLeaks documentation](https://github.com/globaleaks/GlobaLeaks/wiki/)), and is a crucial point in an architectural design aimed to make Tor hidden service easily reachable for all internet users, even if they have not installed Tor. 

Tor2web 3 is an Open Source software released under Free [Affero GPL License](https://github.com/globaleaks/Tor2web/blob/master/LICENSE) based on Python Twisted, Debian Packaged, with a mid-to-long term goal to become a resilient Anonymous Content Delivery Network.

To discuss with developers and tor2web operators join the [Tor2web-Talk@lists.tor2web.org](https://lists.ghserv.net/mailman/listinfo/tor2web-talk) mailing list (Thanks [GreenHost](http://www.greenhost.nl) for hosting it) or join IRC chat on [irc.oftc.net channel #tor2web](https://irc.lc/OFTC/tor2web/T2W_github_user) .

If you need to contact us privately to propose Tor2web specific projects, to involve us as Hermes Center, please do [Contact Us Directly](http://logioshermes.org/home/about-mission/contacts/), we'd love to help you out!

Follow us on [Twitter](https://twitter.com/tor2web) [![Twitter](http://i.imgur.com/wWzX9uB.png)](https://twitter.com/tor2web) 

For more general information, take a look [reference site](https://www.tor2web.org).

# Donate
To support GlobaLeaks Project you can help us with donations that will goes entirely for the software development! 

[![Bitcoin](https://bitpay.com/img/donate-button-sm.png)](https://tor2web.org/bitcoin.html) [![PayPal](https://www.paypalobjects.com/en_US/i/btn/x-click-butcc-donate.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id= 22CAHH6GRRCTC) [![Subscription](https://www.paypalobjects.com/en_US/i/btn/btn_subscribeCC_LG.gif)](https://tor2web.org/paypal.html) [![Flattr](http://api.flattr.com/button/flattr-badge-large.png)](https://flattr.com/submit/auto?user_id=GlobaLeaks&url=https://github.com/globaleaks/globaleaks&title=GlobaLeaks&language=en&tags=github&category=software)

[Help us](http://logioshermes.org/home/about-mission/support-us/) by sending us a small donation!


# Tor2web Documentation
The following sections represent Tor2web documentation:

* [[Features]] section provides a description of the features implemented;
* [[Research]] section documents the ongoing research;
* [[OpenData]] section documents the open data provided by Tor2web.
* [Extra Features](https://github.com/globaleaks/Tor2web/wiki#extra-features) section describe "Tor Browser Download" and "TorCheck" Tor2web facilities;
* [Setup Guide](https://github.com/globaleaks/Tor2web/wiki#setup_guide) section provides setup guidelines;
* [Software Development](https://github.com/globaleaks/Tor2web/wiki#software-development) section documents Tor2web Software development;
* [Infrastructure](https://github.com/globaleaks/Tor2web/wiki#infrastructure) section describes our own development architecture;
* [Contribute](https://github.com/globaleaks/Tor2web/wiki#contribute-to-tor2web) section describes how you can contribute to the Tor2web project.


### Setup guide

Tor2web adopters need a Linux server.

* [[Technical Requirements]] to setup a Tor2web node;
* [[Installation Guide]]: How to install a Tor2web node;
* [[Configuration Guide]]: How to configure a Tor2web node;
* [Maintenance Guide](https://github.com/globaleaks/Tor2web/wiki/Mainteinance) - How to maintain and keep running a Tor2web node;
* [[Advanced Configuration]] - Experimental Performance Tuning for Tor configuration.
* [[Debugging]] - How to debug problem with startup of Tor2web under Linux

### Software development

A developer approaching to Tor2web, needs to be skilled in Python 2.7, having a good knowledge of web communication, Tor networking and Twisted framework.

* [[Code Structure]] is the page containing all the python files of the project, and explain their general function;
* [[Code styling guidelines]]: how to write python code aligned with our standards;
* [[Setting up development environment]]: short explanation of the prerequisite, how setup a test proxy;
* [[Technology selection]]: description, motivation and documentation behind the framework, languages and third party software used by Tor2web.

### Extra Features

Tor2web do provide extra facilities such as:
* [[GetTor]] to download Tor Browser in an automatic way from a single url
* [[CheckTor]] to easily check from a third party site if you're on Tor or not with a simple JS script

### Contribute to Tor2web

[You can contribute in different ways](https://github.com/globaleaks/Tor2web/wiki/Contribute-to-the-project).