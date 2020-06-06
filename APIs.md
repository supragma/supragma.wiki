## Application Programming Interfaces
The data is here. Come on in.

> “You can easily judge the character of a ~~man~~ *system* by how he treats those who can do nothing for ~~him~~ *it*.”
> 
> ― Johann Wolfgang von Goethe (with slight modification)

### What is an API?
An Application Programming Interface (API) is how external parties interact. Similar to how I may interact with you verbally. I send you some words, such as a question, and then you respond with an answer. Why are APIs important? Think of it this way, you rather talk to someone who is easy to understand, kind, well spoken, and thinks before they talk. We must put in lots of thought, design, and care in our implementation and documentation. In this regard, there is lots to do.

### What is there to be concerned about?
API development requires craft and skill.
#### List of concerns
- Security
- Authentication
- Usability
- Encryption
- Documentation
- Understandability
- Backward compatibility (no new versions allowed so get it right the first time)
- Bloat (cap what each API does)
- Creating and grouping APIs
- Deprecation (if an API has a security flaw or exposes person information, we may remove it)
- SDKs for developers
- Monitoring
- RESTful standards
- [Idempotence](https://en.wikipedia.org/wiki/Idempotence)
- HTTP Headers

### Security
- Do not let outside systems overwhelm you (rate limit)
- Make it expensive to call you (charge them their time, or in this case CPU time)
- Make everything start at a single choke point (service discovery)

### Training
Before writing an API take training on best practices and study existing APIs in the system. APIs should be easy to understand, easy to parse, and consistent between implementations.

### Requirements
1. All data shall be externally retrievable
2. APIs shall have rate limits to all external parties
3. No PII shall be available externally
4. APIs shall be RESTful
5. Authentication tokens are given through a [proof of work](./https://en.bitcoin.it/wiki/Proof_of_work) puzzles
6. Authentication tokens are time limited to 1 minute or 60 API calls, whatever comes first
7. All APIs shall use proof of work with [hashcash](./https://en.bitcoin.it/wiki/Hashcash)
8. All APIs shall be backward compatible
9. All APIs shall have through testing end to end
10. All APIs shall be accessible via encrypted channels
11. All APIs shall be documented throughly using [Swagger](https://swagger.io/tools/open-source/)
12. All APIs shall use JSON (sorry XML, I don't like you)
13. All APIs shall be consistent in form
14. APIs shall have one static path for service discovery (*requires extensive security review*)
13. All APIs will have randomized URLs which are tied to a IP which requested service discovery
14. APIs shall use public/private key encryption
15. APIs shall be written to scale with page size of 100
16. APIs shall be idempotent
17. APIs shall take cursors to walk through pages
18. APIs shall be tested for usability
19. Private APIs shall be on port 80
20. Public APIs shall not be encrypted and on port 143

![Yo dawg, can I have a meta API that changes parameters of the API in question?](https://i.imgur.com/5prSDTj.jpg)
