# Security

## Shell

***Always use cipherl with a restricted shell !***

Why ? Because any remote shell could otherwise send message from a node using its signature.
This is required mainly to avoid any human attempts for fraud.

`cipherl` application come with a module callback `cipherl_rs` ("rs" for "restricted shell"). 

**It is strongly recommanded to use this one, or extend it with your own**.

`cipherl_rs` redirect sending functions `cipherl:xxxxx/y' to `erlang:xxxxx/y' equivalents. This imply that message sending is still allowed but unencrypted and not signed. It is up to your application to reject unciphered messages, or allow only some non sensitive messages.

Erlang node must be started using `-stdlib restricted_shell cipherl_rs` (or your own restricted shell callback) to achieve this.

Note that `vm.args`in sample of project contains this start option.

**Removing restricted shell is a serious breach in security. You are aware. Do not blame `cipherl` if you do this...**

## Private key passphrase

It is strongly recommanded to use private key(s) protected with a passphrase.

Passphrase(s) must be stored in a compiled module with : 

* a behaviour `cipherl_passphrase`
* module name provided in config to `cipherl` application
* either debug infos removed from BEAM file, or debug infos crypted.

If one of these protections is missing, `cipherl` application will fail to start.



