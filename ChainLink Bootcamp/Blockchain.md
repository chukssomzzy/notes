
A Blockchain is distributed ledger that maintains a continuous growing list of ordered records, called "blocks", that are linked together and secured using cryptography. 

## What is Blocks?

Blocks are data containers where data is permanently recorded on a blockchain. 

A block records: 
- Transactions 
- Timestamps 
- Hash of the previous block Nonce
- nounce

## What a state machines? 
A state machine is a behaviour model. It consists of a finite number of states and is therefore also called finite-state machine (FSM). Based on the current state and a given input the machine performs state transitions and produces outputs.

## Public & Private Key 
There are two types of encryption:
1. Symmetric encryption 
2. Asymmetric encryption 
### Asymmetric Encryption 
A message can be encrypted with public or private key. If private key is used to encrypt only the public key can decrypt and vice versa. 

### Public Key and Private Key in Blockchain 
Cryptography: 
- anyone can encrypt a message using the recipient's public key. 
- only the private key owner can decrypt messages encrypted with the corresponding public key. 
Authentication: 
- Only the private key owner can sign/authorize transaction (digital signature)
- The public key confirms the senders identity, verifying that the private key holder sent the message.
## Merkle Tree 
A Merkle tree is a binary hash tree, is a data structure for storing data in large dataset and make verification of this dataset super efficient, it an anti fraud mechanism.

> Merkle tree are used to summarize all the transactions in a block, producing an overall digital fingerprint of the entire set of transactions, providing a very efficient process to verify whether a transaction is included in a block. - Andres M. A. 

