> "It's so secure that no one can use it!"
> 
>  -- Raj

Application security is a first order principle for SuPragma. Security comes before any other concern in order to maintain our top value: trust.

## [Design Principles](https://blog.threatpress.com/security-design-principles-owasp/)
See link above.

## Coder Requirements
- Coders shall write highly secure code without harming usability
- Coders shall be trained in security for the tools they are using
- Coders shall adhere to security [principles](./https://blog.threatpress.com/security-design-principles-owasp/)
- Coders shall be prevent abuse from internal (trusted users) and external threats (nation states)
- Coders shall automate tools to check for common security flaws (security fuzzers)
- Coders shall add checks and balances on all code to prevent abuse (rate limits, checksums, signatures)

# Tamper Proof
Based off of [research](https://www.csd.uoc.gr/~hy558/papers/notamper.pdf) we want to prevent external threats coming in from all directions (below from the hypervisor or OS, from the side from malicious hackers, or above, authenticated users). We need crew members to do their part (without them even knowing it) to verify that code which is running on the system is legitimate.

## System Requirements
- Each client shall know the binary of the code running on the server
- Each client will randomly pick a portion of the code to audit
- Upon failure of the system to verify code a client notifies others in the system
- Others can then also verify the same code to ensure the alerter is being truthful
- If everyone agrees the system has been compromised then the system is no longer useful and the crew is disbanded
- The hacked crew can freeze the current state of the system for analysis if they choose
- If this happens, the bad guys win and the system must be redesigned from the ground up with new components and better mitigations