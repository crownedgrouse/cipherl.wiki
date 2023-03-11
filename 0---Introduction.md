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
