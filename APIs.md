## Application Programming Interfaces
### What is an API?
An API is how external systems interact. Similar to how I may interact with you verbally. I send you some words, such as a question, and then you respond with an answer. 

### Training
Before writing an API take training on best practices and study existing APIs in the system. APIs should be easy to understand, easy to parse, and consistent between implementations.

### Requirements
1. All data shall be externally retrievable
2. APIs shall have rate limits to all external parties
3. No PII shall be available externally
4. APIs shall be RESTful
5. Authentication tokens are given through a [proof of work](./https://en.bitcoin.it/wiki/Proof_of_work) puzzles
6. Authentication tokens are time limited to 1 minute or 60 API calls, whatever comes first
7. Proof of work will use [hashcash](./https://en.bitcoin.it/wiki/Hashcash)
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
