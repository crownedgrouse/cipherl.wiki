# FAQ

## "Rogue node" ?

### When is a node considered "rogue" ?

A node is considered rogue by `cipherl` when 
* an invalid challenge authentification is returned by this node
* this node try to authenticate and is not recorded in known_hosts when  `add_host_key`=false

### Can a node be connected unauthenticated ?

**Yes !** but with `trust_mode` set to 1.

`cipherl` monitor any `nodeup` (as well `nodedown`) events and detects if a `cipherl` is running or not on this node.

`cipherl` send an authentication process only if a `cipherl` is running, otherwise give up after a timeout (and potentially having tried several time depending `attempt` parameter). If `trust_mode` is set to 0 (default), node will be considered rogue on such timeout.

This is not necessary an issue that a node is connected and is not authenticated, as `cipherl` will refuse to send a crypt message to it, and decrypt a message from such a node.

**It is up to you to allow or not your(s) application(s) to receive others messages than `cipherl_msg`**

Note : As `conn_timeout`and `hello_timeout` events are sent also to security handlers, you can decide if a node connected without authentication is an issue, and do appropriate actions if required, particularly when `trusted_mode` is set to 1.

