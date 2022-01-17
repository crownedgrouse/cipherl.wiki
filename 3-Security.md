# Security

## Shell

Always use cipherl with a restricted shell ! Why ? Because any remote shell could otherwise send message from a node using its signature.
This is required mainly to avoid any human attempts for fraud.

`cipherl` application come with a module `cipherl_rs` ("rs" for "restricted shell"). 

**It is strongly recommanded to use this one, or extend it with your own**.
