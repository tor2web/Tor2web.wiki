# Intro
This guide provide a complete overview of all the Tor2web configuration features, how to properly configure it, what to pay attention to

# Base Configuration

### Base Host
This is the base hostname for the current tor2web node.
If you run Tor2web on your own domain with your own digital certificate, adjust it to your own domain name.
If you run Tor2web under the Tor2web.org domain with DNS round robin, the use tor2web.org domain.
<pre><code>
basehost = tor2web.org
<pre><code>

### Listening Ports/IP

listen_ip = 194.150.168.70 
listen_port_http = 80
listen_port_https = 443

### Tor Configuration
Tor2web must connect, to forward requests to Tor Hidden Services, to a Tor socks proxy that's usually listening on localhost in port 9050

<pre><code>
sockshost = 127.0.0.1
socksport = 9050
<pre><code>


# Setup Built-in SSL
With Tor2web 3.0 Tor2web now run with SSL built-in with no need of using NGINX or Apache like in previous versions of the software.

In order to setup SSL:
* The key file must be provided in PEM format
* The certificate file must be provided in PEM format, including it's intermediate certificate
* The DH seed (for PFS ciphers) must be generated and provided accordingly to the Getting Started Guide instruction
* The ciphers must be configured to work only with PFS enabled ciphers (default).

<pre><code>
# SSL configuration
sslkeyfile = certs/tor2web.key
sslcertfile = certs/tor2web-intermediate.pem
ssldhfile = certs/tor2web.dh
cipher_list = DHE-RSA-AES256-SHA:DHE-DSS-AES256-SHA:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA
</code></pre>

The configuration of the intermediate certificate, along with the certificate, require you create a single file with the two PEM format files merged together.
The structure of the file is:
* First the Intermediate Certificate
* Second the Tor2web wildcard certificate

# Tor2web Disclaimer Banner

bannerfile = templates/header.xml
staticmap = antanistaticmap

# Logging

### Request Logging

logreqs = False
accesslogpath = logs/access.log

### Debug Logs

debugmode = False
debuglogpath = logs/debug.log

# Blocking and Blocklists

Tor2web, in order to be kept online with reduced server takedown risks, require the setup of several blocking and filtering.

TODO (intro on blocklist and blocklist security/hashing)

### Configuring Blocklist
TODO (what to do and how to configure blocklist for hostname and URL, data format and comments, exception for clear-text blocklist)
blocklist_hashed = lists/blocklist_hashed.txt

### Importing bulk blocklist

blocklist_cleartext = lists/blocklist_cleartext.txt

### Remotely importing blocklist 
This feature is still not implemented, please look TODO: Ticket
 (how to configure a remote URL to download blocklist)

### Export Blocklist
This feature is still not implemented, please look TODO: Ticket

### Blocking Crawler with robots
TODO (method to block robots.txt crawler)
blockcrawl = True

### Blocking Crawlers's User Agents
TODO (method to block directly Crawler and/or nasty UA)
blocked_ua = lists/blocked_ua.txt



# Notification Settings

### Abuse Notification
smtpmailto_notifications = y@lists.tor2web.org

### Exception Handling Notification
smtpmailto_exceptions = y@lists.tor2web.org

### Email Account for Notification
# Mail configuration for automatic exceptions notification and user abuse notice 
smtpuser = x@gmail.com
smtppass = x
smtpmail = x@gmail.com
smtpdomain = smtp.gmail.com
smtpport = 587


# Misc settings

### Redirect Tor users.
Tor2web detect Tor users connecting to Tor2web and redirect them to the TorHS .onion address.
To do so, it download from oonionoo the databases of Tor Exit Node once every X seconds, by default 10 minutes.
exit_nodes_list_refresh = 600
