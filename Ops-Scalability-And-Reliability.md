> "Scale and reliability shall be a first order primitive for any new feature or functionality. Plan for success of your users otherwise when you are swimming in users you'll question your upstream decisions which took you into a swamp."
> 
> --Raj

## Requirements
- The system shall not depend on any external dependencies
- The system shall not use any TLS encryption (all encryption will be using quantum-safe encryption)
- The system shall work without having to register a domain name (Use IPs and override clients /etc/hosts for domains)
- The system shall be able to withstand a DDOS attack
- The system shall be able to withstand nation state attacks
- The system shall be able to withstand it's entire user base being malicious
- The system shall require no devops
- The system shall require sign off from a majority of users to perform an update
- The system shall rate limit all IPs
- The system shall only expose port 80 and only rely on homomorphic encryption (port 80 is picked intentionally)
- The system shall allow any front-end, granted it complies with authentication mechanisms
- The system shall impose proof of work (expensive to the caller) for all open APIs
- The system shall be able to withstand physical access attacks to the server(s)
- The system shall be able to withstand physical access attacks to the clients

## Eventual Goals
- The system shall be self healing
- The system shall be self defending
- The system shall be self monitoring
- Clients shall monitor and notify users if the system is down or being harmed
- The system shall be self updating

Sometimes it's better to just point to a great reference -> See [Google's Site Reliability book v1](https://landing.google.com/sre/sre-book/toc/index.html) and [v2](https://static.googleusercontent.com/media/landing.google.com/en//sre/static/pdf/SRS.pdf).

![100% uptime? Hell, I'll give you 200% uptime!](https://i.imgur.com/no5ai5j.jpg)