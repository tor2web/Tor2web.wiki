Tor2web does expose to the Tor Hidden Service web server that a client is not coming from Tor, but from Tor2web.

Some Tor Hidden Service may not like to be accessible from Tor2web, and in that case they can detect requests coming from Tor2web and block it with appropriate error page or HTTP error coe.

Tor2web 3.0 send the following header in each request:

    X-tor2web':'encrypted'

