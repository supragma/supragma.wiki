> "Security by obscurity is dumb by itself but takes up the one most precious resource of a hacker: time."
>
> --Raj

# Operational Security
Operations team must enforce:
- All outbound traffic is blocked (except during boot up process)
- All accounts must have 2FA enabled
- All secrets must be properly managed
- Audits must be automated via software
- Firewall frequently setting only allowed inbound IPs (TBD if this prevents usability)

## Database security
Follow all steps given [here](https://severalnines.com/database-blog/how-secure-your-postgresql-database-10-tips).

## OS security
Follow all steps given [here](https://www.nccgroup.trust/globalassets/our-research/us/whitepapers/2018/improving-embedded-linux-security-yocto3.pdf).