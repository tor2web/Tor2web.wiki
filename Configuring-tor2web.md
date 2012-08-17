# Intro
This guide provide a complete overview of all the Tor2web configuration features, how to properly configure it, what to pay attention to

# Setup SSL
TODO (describe the ciphers to be used and PFS requirements)

### Built-in SSL
TODO (describe configuration and setup for built-in SSL)

<pre><code>
sslenable = true
sslcertfile = certs/tor2web.pem
sslkeyfile = certs/tor2web.key
sslcacert = certs/tor2web-intermediate.pem
</code></pre>

# Blocklist
TODO (intro on blocklist and blocklist security/hashing)

### Configuring Blocklist
TODO (what to do and how to configure blocklist for hostname and URL, data format and comments, exception for clear-text blocklist)

blocklist = blocklist.txt

### Remotely importing blocklist 
TODO (how to configure a remote URL to download blocklist)

### Export Blocklist
TODO (how to enable remote export of blocklist)

# Internet Crawler
TODO (explaination on why internet crawler are a sensitive matter for deep web)

### Blocking Crawler with robots
TODO (method to block robots.txt crawler)
blockcrawl = True

### Blocking Crawlers's User Agents
TODO (method to block directly Crawler and/or nasty UA)
blocked_ua = blocked_ua.txt


===== Prepare from here the config file description

# Tor2web configuration file
[main]
debugmode = False
logreqs = False
debuglogpath = logs/debug.log
accesslogpath = logs/access.log
listen_ip = 194.150.168.70 
listen_port_http = 80
listen_port_https = 443

# This is the base hostname for the current tor2web node
basehost = tor2web.org

# This is the SOCKS host and port on which Tor is listening
sockshost = 127.0.0.1
socksport = 9050

# SSL configuration
sslkeyfile = certs/tor2web.key
sslcertfile = certs/tor2web-intermediate.pem
ssldhfile = certs/tor2web.dh
cipher_list = DHE-RSA-AES256-SHA:DHE-DSS-AES256-SHA:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA

bannerfile = templates/header.xml
staticmap = antanistaticmap
blockcrawl = True
blocked_ua = lists/blocked_ua.txt
blocklist_cleartext = lists/blocklist_cleartext.txt
blocklist_hashed = lists/blocklist_hashed.txt

# Mail configuration for automatic exceptions notification and user abuse notice 
smtpuser = x@gmail.com
smtppass = x
smtpmail = x@gmail.com
smtpmailto_exceptions = y@lists.tor2web.org
smtpmailto_notifications = y@lists.tor2web.org
smtpdomain = smtp.gmail.com
smtpport = 587

# Exit nodes list refresh period in seconds
exit_nodes_list_refresh = 600