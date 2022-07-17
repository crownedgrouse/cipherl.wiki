# Tests

`cipherl` use a big bunch of unit tests and common tests. Each configuration option is tested independently with their different possible cases.

If however you detect an issue, please open a ticket describing issue (this should allow to reproduce) or better propose a PR, with a non regression test if possible. 

## Alice and Bob

Alice and Bob are the well known persons in cryptography. They are also used in common tests where Alice is local node, and Bob remote node.

Each node have its own SSH directory under `priv/test`, with several flavors of SSH private key. 
```
priv/
└── test
    ├── alice
    │   └── .ssh
    │       ├── id_dsa.1024
    │       ├── id_ecdsa.25519
    │       ├── id_ecdsa.256
    │       ├── id_ecdsa.384
    │       ├── id_ecdsa.521
    │       ├── id_rsa.key
    │       └── known_hosts
    └── bob
        └── .ssh
            ├── id_dsa.1024
            ├── id_ecdsa.25519
            ├── id_ecdsa.256
            ├── id_ecdsa.384
            ├── id_ecdsa.521
            └── id_rsa.key
```
Depending what kind of key used, a symbolic link to Private key used will be done. (For instance, `id_rsa` on `id_rsa.key`).

Private keys have a passphrase "alice" for Alice's keys and "bobbob" for Bob's keys (as simply "bob" is too short for Openssl).

## Important to know

Common tests use a `-DTEST=1` compilation option that change `cipherl` code : 

* Rogue node is not disconnected but a log (info level) is raised instead: _"cipherl would have disconnect node xxx"_
* Messages are still sent to security handler (common test is using its own to control behavior of cipherl)
* Compilation will raise a warning: _"Compiling specially for common tests. Do not use in production."_
* Application start will raise a log (warning level) : _"!!! Compiled for common tests. Do not use in production."_

Reason is to permit to stop node Bob during tests when Bob would have been disconnected by Alice.

:warning: Do not use `debug` or `TEST` compilation directive for release aimed to go in Production.