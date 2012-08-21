# Intro
This guide provide a complete overview of all the Tor2web configuration features, how to properly configure it, what to pay attention to

# Base Configuration

### Base Host
This is the base hostname for the current tor2web node.
If you run Tor2web on your own domain with your own digital certificate, adjust it to your own domain name.
If you run Tor2web under the Tor2web.org domain with DNS round robin, the use tor2web.org domain.
<pre><code>
basehost = tor2web.org
</code></pre>

### Listening Ports/IP

<pre><code>
listen_ip = 194.150.168.70 
listen_port_http = 80
listen_port_https = 443
</code></pre>

### Tor Configuration
Tor2web must connect, to forward requests to Tor Hidden Services, to a Tor socks proxy that's usually listening on localhost in port 9050

<pre><code>
sockshost = 127.0.0.1
socksport = 9050
</code></pre>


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

<pre><code>
bannerfile = templates/header.xml
staticmap = antanistaticmap
</code></pre>

# Logging

### Request Logging

<pre><code>
logreqs = False
accesslogpath = logs/access.log
</code></pre>

### Debug Logs

<pre><code>
debugmode = False
debuglogpath = logs/debug.log
</code></pre>

# Blocking and Blocklists

Tor2web, in order to be kept online with reduced server takedown risks, require the setup of several blocking and filtering.

TODO (intro on blocklist and blocklist security/hashing)

### Configuring Blocklist
TODO (what to do and how to configure blocklist for hostname and URL, data format and comments, exception for clear-text blocklist)

blocklist_hashed = lists/blocklist_hashed.txt
</code></pre>

### Importing bulk blocklist

<pre><code>
blocklist_cleartext = lists/blocklist_cleartext.txt
</code></pre>

### Remotely importing blocklist 
This feature let you import a remote blocklist, this probably due to the intention of the node administration to delegate to another node administration the maintenance of the blocklist.

This feature is still not implemented, please look at https://github.com/globaleaks/Tor2web-3.0/issues/25 

### Blocking Crawler with robots
TODO (method to block robots.txt crawler)
<pre><code>
blockcrawl = True
</code></pre>

### Blocking Crawlers's User Agents
TODO (method to block directly Crawler and/or nasty UA)
<pre><code>
blocked_ua = lists/blocked_ua.txt
</code></pre>

# Notification Settings

### Abuse Notification
<pre><code>
smtpmailto_notifications = y@lists.tor2web.org
</code></pre>

### Exception Handling Notification
<pre><code>
smtpmailto_exceptions = y@lists.tor2web.org
</code></pre>

### Email Account for Notification
<pre><code>

# Mail configuration for automatic exceptions notification and user abuse notice 
smtpuser = x@gmail.com
smtppass = x
smtpmail = x@gmail.com
smtpdomain = smtp.gmail.com
smtpport = 587
</code></pre>


# Misc settings

### Redirect Tor users.
Tor2web detect Tor users connecting to Tor2web and redirect them to the TorHS .onion address.
To do so, it download from oonionoo the databases of Tor Exit Node once every X seconds, by default 10 minutes.

<pre><code>
exit_nodes_list_refresh = 600
</code></pre>