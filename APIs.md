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
5. APIs shall not have authentication
6. All APIs shall be backward compatible
7. All APIs shall have through testing end to end
8. All APIs shall be accessible via encrypted channels
9. All APIs shall be documented throughly using Swagger
10. All APIs shall use JSON
11. All APIs shall be consistent in form
12. APIs shall have one static path for service discovery (*requires extensive security review*)
13. All APIs will have randomized URLs which are tied to a IP which requested service discovery
14. APIs cannot depend on TLS encryption and must use strong homomorphic encryption (each request must be computationally expensive for the caller)
