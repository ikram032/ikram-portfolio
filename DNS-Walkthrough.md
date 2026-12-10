# DNS Walkthrough: How a Website Address Connects to a Host

DNS (Domain Name System) works like the internet's phonebook. People use easy-to-remember website names, while computers communicate using numerical IP addresses. DNS translates the name a visitor enters into the address of the server that hosts the website.

A **CNAME (Canonical Name) record** is an alias: it points one domain name to another domain name instead of directly to an IP address. For example, if a site is hosted at `ikramhossain.netlify.app`, a CNAME for `www.ikramhossain.com` can direct visitors to that hosting name. The hosting provider can change its underlying server IP addresses without requiring the visitor-facing name to change.

## What happens when someone visits a website?

1. **Resolver:** The browser first checks whether it already has a saved (cached) answer. If it does not, it asks a DNS resolver, often operated by the visitor's internet provider or a public DNS service. The resolver looks up the address on the visitor's behalf.
2. **Nameserver:** If the resolver does not already have a cached answer, it follows the DNS hierarchy. It asks a root nameserver, then the relevant top-level-domain nameserver (such as `.com` or `.app`), and then the domain's authoritative nameserver.
3. **Record:** The authoritative nameserver checks the domain's DNS records and returns the matching entry. This may be a CNAME pointing to another hostname or an A record containing an IPv4 address.
4. **Response and connection:** The answer is returned to the resolver, which may cache it and sends it back to the browser. The browser now knows where to connect. It establishes an HTTPS connection to the hosting server, requests the website files, and displays the page.

In short, DNS finds the server address; HTTPS then protects the connection between the browser and the website host.