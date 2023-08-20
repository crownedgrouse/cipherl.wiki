# Configuration

## SSH application

## CIPHERL application

> :eyes: Security check will be done at init, before allowing a new node, and as well after any local `ssh` application restart.

### Configuration parameter list

Below parameter can be set in `sys.config` for `cipherl` application key entry.

| Option | Type | Default | Since | Description | 
| ---: | :---: | :---: | :---: | --- |
| [`add_host_key`](#add_host_key) | Boolean | false | 0.0.1 | Allow addition of new entries in `USERDIR/known_hosts` |
| [`attempt`](#attempt) | Integer (0..100) | 10 | 0.0.1 | Attempts number during Timeout |
| [`check_rs`](#check_rs) | Boolean | true | 0.0.1 | Check a restricted shell is used |
| [`hidden_node`](#hidden_node) | Boolean | false | 0.0.1 | Allow hidden node to connect |
| [`local_node`](#local_node) | Boolean | false | 0.0.1 | Allow send and receive from local node |
| [`mod_passphrase`](#mod_passphrase) | Atom | | 0.0.1 | Module to be used for private key passphrase(s) |
| [`nonce_sched_id`](#nonce_sched_id) | Boolean | false | 0.0.1 | Treat nonce reference per scheduler_id |
| [`nonce_tolerance`](#nonce_tolerance) | Positive integer | 0 | 0.0.1 | Tolerance in nonce being smaller than current for node |
| [`rpc_enabled`](#rpc_enabled) | Boolean | false | 0.0.1 | Allow `cipherl` to be called via `rpc`/`erpc` |
| [`security_handler`](#security_handler) | Atom list | [] | 0.0.1 | List of security handlers to be added |
| [`system_dir`](#system_dir) | String | /etc/ssh | 0.0.1 | System directory where SSH private host key is stored |
| [`ssh_dir`](#ssh_dir) | Atom [`system`\|`user`] | `user` | 0.0.1 | SSH directory allowed to be used for keys |
| [`ssh_pubkey_alg`](#ssh_pubkey_alg) | Atom | ssh-ecdsa-nistp521 | 0.0.1 | SSH public algorithm used | 
| [`trust_mode`](#trust_mode) | Positive integer | [0\|1] | 0.0.1 | See description|
| [`user_dir`](#user_dir) | String | /home/*LOCALUSER*/.ssh | 0.0.1 | User directory where SSH private key is stored |


### `add_host_key`

If enabled (true), `cipherl` will add new entries in `USERDIR/known_hosts` for nodes allowed to connect (i.e verified).

If disabled (false), only nodes with host already recorded in `USERDIR/known_hosts` will be authorized. This imply to manage `USERDIR/known_hosts` manually, or having composed it after a learning mode period. 

> :warning: if `add_host_key=false`, remind to add all valid hosts , in particular if your Erlang network use distribution to fallback nodes that could be easily forgotten.

> :bulb: `add_host_key=true` could be used in *learning mode* at beginning to create `USERDIR/known_hosts`, then disabled for production. Files created **should** be however verified manually after that.

### `attempt`

Number of attempts to check a node is running `cipherl` after connecting to local node, before Timeout.

Timeout is based on [Net Tick Time](https://www.erlang.org/doc/man/net_kernel.html#get_net_ticktime-0), generally 60 seconds, but can be tuned.

If set to 1, `cipherl` will try only one another time at Timeout.

If set to 0, `cipherl` will not wait any Timeout and require `cipherl` to be running at Node connection (**Dangerous !!!**).

A value of 3 mean that 3 attempts will be done (including the one at end of Timeout), so each 20 seconds for a Net Tick Time of 60 seconds.

💡  If 0.6 seconds (max value 100) is still too long, consider reducing Net Tick Time (but must be done on all nodes).

⚠️ A value greater than 100 will be considered 100.

👀 Event `conn_timeout`  is raised on security handler(s) when `cipherl` is not running on connecting Node at Timeout. This is not necessary an issue (See [FAQ](https://github.com/crownedgrouse/cipherl/wiki/5-FAQ#can-a-node-be-connected-unauthenticated-) about this).

🧠 attempt=0 should probably be used only when Erlang kernel `dist_auto_connect` pararameter is `never` and node connection is done when `cipherl` is garantied to be running on both Alice and Bob. Use with extrem care.

### `check_rs`

Check that a restricted shell is used at start and at each security check. 

`cipherl` will fail to start if this option is `true` (default !) and no restricted shell is found. 

> :brain: Restricted shell must be invoked at start with erl argument `-stdlib restricted_shell ...`

> :warning: Disable use of a restricted shell is a serious security breach. A warning will be raised with a disclaimer in such case. **You are aware, do not blame `cipherl` !**

> :bulb: You can write your own [restricted shell](https://www.erlang.org/doc/man/shell.html#restricted-shell), but it is strongly recommended to extend a `cipherl_rs` copy. A warning will be raised at start if module found is not named `cipherl_rs`, with a disclaimer.

### `hidden_node`

If enabled (true), `cipherl` will allow hidden node.

If disabled (false), hidden nodes will not be authorized, even if authentication challenge is valid. 

### `local_node`

If enabled (true), local node will be allowed to send and receive encrypted messages to/from itself.

> :eyes: : `local_node=true` can be used only if identity of (a valid) node is not important.

If disabled (false), local node will not be allowed to send or decrypt message to/from itself.

> :eyes: if `local_node=false`, it is mainly a security from use of `cipherl` functions by a (even valid) remote node at local node via `rpc` when `rpc_enabled=true`. 

> :bulb: Application using `cipherl` can/should also manage nodes allowed to send all or part of messages, as sending node is part of `cipherl_msg`.

### `mod_passphrase`

Module to be used for private key(s) passphrase storage.

> :eyes: Passphrase module avoid to pass sensitive information in configuration or Erlang VM start arguments.

> :warning: Source file **must** not be available in release, obviously. Consider use of `{include_src, false}.` in  your `relx.config`.

> :bulb: See also [Security](https://github.com/crownedgrouse/cipherl/wiki/3-Security#private-key-passphrase).

> :brain: Remind to add your module as part of your release.

### `nonce_sched_id`

Default to `false`. If `true`, treat nonce reference, for a remote node, per scheduler Id. This means that control that nonce is increasing is done per scheduler Id locally. This can avoid false positive errors among several workers under heavy load message treatment.

> :bulb: If used in conjunction, `nonce_tolerance` (see hereafter) is used per scheduler Id too. 

> :brain: `nonce_sched_id` is NOT an alternative to `nonce_tolerance`. Depending time to treat messages among several workers, even on same scheduler Id, a `nonce_error` can still occurs. Both options are then allowed at same time.

### `nonce_tolerance`

Nonce is guaranteed to be monotonically increasing at node sending message, but order of treatment cannot be guaranteed at recipient side, depending architecture of application using `cipherl` (number of schedulers, workers and time to treat messages...).

So if recipient is an application with several workers and/or several schedulers, a valid message with a nonce smaller than the last nonce known for sender node can be treated by `cipherl`. In such case `cipherl` will refuse to return real message, but will return `nonce_error`.

If such problem happen too frequently, consider set `nonce_tolerance` to a positive integer. Then difference between current last nonce value and nonce found in message to be decrypted MUST be lower than this value in order `cipherl` to return real message.

💡 logger entry at level `debug` will be raised when `cipherl` apply tolerance. 

⚠️ this disposition is a security breach in non repudiation. Use this with care, by setting a limited tolerance, and only if a replay of an already sent message is not a big issue during time tolerance.

👀 it is recommended to let workers to ask sender to send another message instead, when receiving `nonce_error`

### `rpc_enabled`

If enabled (true), `cipherl` is allowed to be called via `rpc`/`erpc`, otherwise not.  Default to false.

Warning log and event `{rpc_disabled, {Pid, ONode, DNode}}` will be raised if `erlang:process_info(Pid, initial_call)` return is not a tuple, or is `{rpc, _ , _}` or `{erpc, _, _}`.

> :warning: Allowing rpc/erpc permit a remote node to send a valid message as local node, to local node or to any other node. 

> :brain: A pending node can call a rpc command during the challenge time. **It is strongly discouraged to active this option**, or with at least `add_host_key=false` (hosts are already known).

### `security_handler`

List of security handler(s) to be added to gen_event `cipherl_event` at start. Handlers in this list are considered mandatory and **must** be present at each security check, otherwise `cipherl` will stop.

Checksum of module will also be checked at each security check and **must** be the same than the one at start, otherwise cipherl will stop. This to protect from any attempt to silently change it at run-time. The only way to update is to restart `cipherl` with new handlers, this event is traced in logs at level `alert`.

> :bulb: Handler(s) can be added later by other application(s), but will be considered optional. Removing them will not raise a security issue.

> :eyes: See [security event list](https://github.com/crownedgrouse/cipherl/wiki/3-Security#security-event-list) and [example](https://github.com/crownedgrouse/cipherl/wiki/3-Security#security-handler-example).

### `system_dir`

Directory holding the server's files. [See Erlang documentation](https://www.erlang.org/doc/man/ssh_file.html#SYSDIR).

### `ssh_dir`

Tell `cipherl` what SSH directory to be used for private key selection: SYSDIR `system`, USERDIR `user` (default).

### `ssh_pubkey_alg`

SSH public key algorithm to be used. Default to `ssh-ecdsa-nistp521`.

> :brain: Be careful that passphrase returned by `mod_passphrase` **must** be compatible with algorithm chosen here.

### `trust_mode`

Default to 0. Set the security level among : 

0. Only authenticated nodes are allowed to connect to node
1. Non authenticated nodes are not considered rogue after `node_timeout`

### `user_dir`

Directory holding the user's files. [See Erlang documentation](https://www.erlang.org/doc/man/ssh_file.html#USERDIR).








