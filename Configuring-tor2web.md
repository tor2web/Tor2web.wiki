# Intro

# Requirements

## Domain Name

## Wildcard digital certificate

## Fixed Public IP address

# Setup SSL

## NGINX option
TODO (describe configuration and setup)

## Built-in SSL
TODO (describe configuration and setup for built-in SSL)

sslenable = true
sslcertfile = certs/tor2web.pem
sslkeyfile = certs/tor2web.key
sslcacert = certs/tor2web-intermediate.pem

# Blocklist
TODO (intro on blocklist and blocklist security/hashing)

## Configuring Blocklist
TODO (what to do and how to configure blocklist for hostname and URL, data format and comments, exception for clear-text blocklist)

blocklist = blocklist.txt

## Import blocklist 
TODO (how to configure a remote URL to download blocklist)

## Export Blocklist
TODO (how to enable remote export of blocklist)

# Internet Crawler
TODO (explaination on why internet crawler are a sensitive matter for deep web)

## Blocking Crawler with robots
TODO
blockcrawl = True

## Blocking Crawlers's User Agents
TODO
blocked_ua = blocked_ua.txt