This page describes how we authenticate clients using the system and required security measures.

1. SuPragma does not use passwords
2. Private and public keys are stored on client endpoints
3. Client keys are automatically rotated every month
4. New keys are signed by the old keys to keep a chain of trust
5. A history of public keys is available for each user
4. New endpoints are validated with email and SMS messages
5. Each new user is required to have email and a phone number
6. Users are notified when a new device is registered
7. Client side apps need to be unlocked (fingerprint, local pin, etc)
8. Clients get a one time unlock code which is a mix of words and a few numbers (ex: BrownLimoBenchToolBeans43)
9. Users are notified when their one time code is used and a new one is supplied
10. Users are told to put their code in their wallet or purse and treat it like a credit card number
11. Clients are notified if they use their device from a new IP
12. All activities of the client are logged and publicly accessible
13. All requests to the server are signed by the 
14. If a user is compromised all their keys are deleted but only if the one time unlock code is supplied
15. An account can only be disabled or deleted if the one time code is supplied
16. Users can log into new devices via an email (passwordless login)
17. Tokens for passwordless login only last 10 minutes
18. Users can revoke all their devices with their backup code
19. Any place which takes backup codes will lock up for 1 minute if 10 bad attempts are made
20. Any secret stored on a client device is stored using a local pin code
21. The pin code is use to decrypt the private and public keys and is never stored on the device
22. All private URL paths are randomized and tied to a device and IP

## Open questions
1. How do you prevent a hijacked email account?
2. How do you prevent someone simcard swap attacks?