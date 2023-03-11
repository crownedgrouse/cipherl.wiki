# Introduction

*cipherl* was created according to those observations :

* Basic Erlang distribution is not secure. See [this](https://www.erlang.org/doc/reference_manual/distributed.html#security).
* Enabling TLS distribution is not easy. See [this](https://www.erlang.org/doc/apps/ssl/ssl_distribution.html).
* SSH keys are generally available on host.
* TLS distribution does not guarantee message sender identity, nor fraudulent replay of a stolen valid message.

## Insecure cases

Below are (non exhaustive) insecure cases that *cipherl* can address : 

* Cookie is sniffed on network by an attacker and nodes are accepting any node to connect.
* Cookie is sniffed on network by an attacker and a valid short name node is down. Attacker can start a node with same short name and access to other nodes.
* Message is (voluntarily or involuntarily) sent to a node from another legal node that should not be allowed to do this.

Once an attacker can access to an Erlang nodes network, any message can be sent to any node accepting connection.

## What *cipherl* provide ?

* crypting
* non repudiation
* replay protection

*cipherl* is an Erlang application that can be started as part of any node, with goal to be used by other application to send and receive message in a secure way.

*cipherl* is monitoring node up and down and manage local node access depending Erlang configuration and hosts allowed to connect.
For nodes allowed to connect, local public key is sent to *cipherl* at remote node. This public key will be used by remote node to crypt payload, which will be decrypted by private key, once sender is verified from signature.

When a message need to be sent to another node, payload is crypted and a new message is sent to recipient, embedding a signature and others informations for recipient.

Recipient ask to local *cipherl* to verify signature and return decrypted payload if valid.

Crypted payload contains a monotonic nonce that must be increasing from former one, stored on recipient node side. If signature is valid and nonce higher (and not equal) than former one, this new nonce becomes new reference.

Crypted payload contains also a mandatory non empty random seed, to make fraudulent decrypt attempts more complex. An empty seed in payload after decrypting will be considered a security issue and real message not delivered.

## How it works ?

Below is described the general process for authentication between the well known Alice and Bob, both Erlang nodes.

| Alice | Message | Bob | 
| :---: | :---: | :---: | 
| cipherl | :arrow_left:  nodeup  | Node start | 
| cipherl | cipherl_hello :arrow_right: | cipherl | 
| cipherl | :arrow_left: cipherl_auth | cipherl |
| cipherl | cipherl_auth :arrow_right: | cipherl |

1. `cipherl` **A** monitor node connection
2. `cipherl` **A** receive `nodeup` event and mark **B** as pending node
3. `cipherl` **A** check **B** is joining global naming
4. `cipherl` **A** find PID to use to send challenge to **B**
5. `cipherl` **A** send a `cipherl_hello` to **B**, containing A public key, a Nonce and SSH algos handled at **A**
6. `cipherl` **B** check SSH algos at **A** is compatible, and if not mark **A** as `failing_cipher` node
7. `cipherl` **B** send back to **A** a `cipherl_auth` message, with its own public key, a Nonce and a payload of both Nonce **A** and **B** and a mandatory random value, crypted with **A** public key and signed by **B**
8. `cipherl` **A** verify signature, decrypt payload with its private key. **B** considered Rogue if signature invalid.
9. `cipherl` **A** verify that Nonce **A** in payload is the one sent in his `cipherl_hello` and random value is not empty, and clear Nonce **B** is the same than the one in crypted payload
10. If OK, `cipherl` **A** store Nonce **B** as new reference and mark **B** as valid node
11. `cipherl` **A** send back to **B** a `cipherl_auth` message using **B**'s public key received in 7.  

:bulb: Any node can start a challenge first by sending a `cipherl_hello`, as hidden nodes are not raising a nodeup event.

:warning: Any node can re-challenge another node at any time

:brain: `cipherl` A will re-challenge a node B if a PID change occured in global naming for B (a restart for instance)
