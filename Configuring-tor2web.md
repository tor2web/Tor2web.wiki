# Intro
This guide provide a complete overview of all the Tor2web configuration features, how to properly configure it, what to pay attention to

# Setup SSL
TODO (describe the ciphers to be used and PFS requirements)

### NGINX option
TODO (describe configuration and setup)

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