> "Security by obscurity is dumb by itself but takes up the one most precious resource of a hacker: time."
>
> --Raj

# Operational Security
Operations team must enforce:
- All outbound traffic is blocked
- All secrets must be properly managed
- Audits must be automated via software
- Access shall be granted on port 80 (all code touched by port 80 must be highly scrutinized)
- One random port shall be open for subsequent requests for 1 minute until another port is randomly chosen
- The random inbound port shall be locked down to IPs which have been granted access from port 80
- Port 143 (I love you) shall be used for API access via a RESTful interface (only read operations on the database are allowed enforced with a read-only user on the database)
- Port 143 shall not be encrypted and openly available
- Firewall shall be frequently set to only allowed inbound IPs

## Database security
Follow all steps given [here](https://severalnines.com/database-blog/how-secure-your-postgresql-database-10-tips). API access shall use a read-only database user.

## OS security
Follow all steps given [here](https://www.nccgroup.trust/globalassets/our-research/us/whitepapers/2018/improving-embedded-linux-security-yocto3.pdf).

![I know that look well.](https://i.imgur.com/rqPn5qD.png)