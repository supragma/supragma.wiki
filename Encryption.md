This page starts out with a primer to encryption. If you already know about public and private key encryption (asymmetric encryption), you can skip the start and jump to how the system uses encryption. 

## What is encryption?
Encryption allows for messages to be passed or stored so that you can tell where a message originated from (authentication), privacy (no one besides those who should have access can read it), and integrity (it is obvious if someone tamper or messes with the message).

## Public and private key encryption
Public and private keys are essentially secrets that allow for something in clear text be converted to something which cannot be understood without the associated key.

## Public key encryption
If you encrypt with the public key, you can decrypt with the private key. Only the person with the private key can decrypt, so you can be certain only the intended recipient is reading it (unless someone else stole the private key). This ensures privacy and integrity. We do not know who sent the message however only doing this. More on how to know who sent the message as well below. 

### Public key encryption example
I want my friend to send me some sensitive information that I do not want anyone else reading. I have my friend encrypt the message with my public key. Now, granted I am certain no one has stolen my private key, I can be certain that only I can read the information my friend sent me.

## Private key encryption
If you encrypt with the private key, you can decrypt with the public key. Anyone with the public key can decrypt, so you do not get privacy. You do however get authentication (people who decrypt know it's from the person holding the private key) and integrity (if they were able to decrypt it, they know it came from the private key holder). Since the public key is available to all, the message is readable by all.

### Private key encryption example
I want to broadcast a message to the world but want to make sure everyone knows it came from me. I want to make sure that no one messes with my message. Granted that my private key was not stolen, the world can be certain the message came from me. To do so I encrypt my message with my private key and publicly post the message to the world on my website. I may post the message in clear text but also the encrypted version so that people who want to make sure it came from me can do so by taking my public key and decrypting it. This is good practice. Trust but verify.

## One way hashing
Let us say we do not want to go through the hassle of dealing with private and public keys but we still want to make sure the data we received was as sent. We would use a hash. Hashing is not encryption. Encryption allows for you to transition between the original clear text message to and from the jumbled messages. Hashing is one way. You cannot take a hash and figure out the original message (that is an oversimplification, but for this primer I am not going to talk about hash lookup tables).

### Hashing example
I want to send a message to my friends but don't want the hassle of dealing with keys. It is important that they receive it how I sent it (I do not want them getting the message modified). I could send them the clear text message via email, and then send them the hash of the message over text message. When my friend gets the message, he/she can also use the same hash method to verify the message has integrity (no one messed with it). 

### Another hashing example
