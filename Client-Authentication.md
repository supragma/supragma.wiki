> "It is better to know yourself than to know who the client is that is connecting to your server."
> 
> --Raj

This page describes how we authenticate clients using the system and required security measures.

- SuPragma shall not use passwords
- Private and public keys shall be stored on client endpoints [(SEAL library)](https://github.com/microsoft/SEAL/releases/tag/v3.5.4)
- Client keys shall automatically be rotated every month
- New keys shall be signed by the old keys to keep a chain of trust
- A history of public keys shall be available for each user
- New endpoints shall be validated with email and SMS messages
- Each new user shall be required to have email and a phone number
- Users shall be notified when a new device is registered
- Client side apps shall need to be unlocked (fingerprint, local pin, etc)
- Clients shall get a one time unlock code which is a mix of words and a few numbers (ex: BrownLimoBenchToolBeans43)
- Users shall be notified when their one time code is used and a new one is supplied
- Users shall be told to put their code in their wallet or purse and treat it like a credit card number
- Clients shall be notified if they use their device from a new IP
- All activities of the client shall be logged and publicly accessible
- All publicly accessible data shall be partially scrambled to prevent de-anonymization
- All requests to the server shall be signed client
- All requests to the server from the client shall have an incremental integer via homomorphic encryption which is sent back increased by a secret number between 0 and 1000
- Clients shall negotiate this secret number on time of registration of IP and device
- Clients shall be notified each time a new IP and device combination is used 
- If a user is compromised all their keys shall be deleted but only if the one time unlock code is supplied
- An account shall be disabled or deleted if and only if the one time code is supplied
- Users shall be able to log into new devices via an email (passwordless login)
- Tokens for passwordless login only last 10 minutes
- If a passwordless link has expired the user shall be required to request another one
- The user shall be warned that the passwordless link is sensitive and cannot be shared
- Users can revoke all their devices with their backup code
- A user shall have their current device revoked as well and they are told the passwordless token they are about to receive will expire after 10 minutes which will result in complete lockout (not reversible)
- The system shall detect when an account is completely locked out and it will delete the user and free a seat
- If a user is locked out completely they must create a new account via invite 
- Upon revoking all devices a new device must be registered 
- Any place which takes backup codes will lock up for 1 minute if 10 bad attempts are made
- Any secret stored on a client device is stored using a local pin code
- The pin code is use to decrypt the private and public keys and is never stored on the device
- A client pin shall be 6 digits and unique to their device
- The user shall be told to write down the pin number and put it in their purse or wallet
- If a user puts in 3 bad pin attempts the client shall do a 1 minute lockout
- The system shall use randomized URL paths and tie them to the combination of a device and IP
- Upon deletion of an account collaborators in the system across crews shall broadcast the user has left the system

## Open questions
- How do you prevent a hijacked email account?
One mitigation here is that we do notifications to both emails and SMS at the same time. A adversary would have to control both to go unnoticed. All email security notifications are mandatory and you can delete your account to turn them off.

- How do you prevent someone simcard swap attacks?
We never send sensitive information over SMS because it is insecure. We do however send notifications. All security notifications are mandatory and you can delete you account to turn them off.

![Gandalf doing some gangster ass authentication shit.](https://i.imgur.com/OzK2Yxj.jpg)