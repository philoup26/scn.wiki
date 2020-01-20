# Secret Communications Network

## Terminology

### keyBank
Database of one time pad keys not yet assigned 
to any individuals (users). 

### packet
1MB files containing raw pure randomness. During the testing phase, this will
contain pseudorandom data and will hopefully be switched to a purer form of 
randomness when the time comes.

### User
Individual using the software which has the following rights:

- Retrieve purely random data from a keybank
- Share purely random data localy to use as a one time pad with another user
- Access a trusted server and communicate with it using one time pad encryption

### Server


