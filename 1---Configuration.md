# Configuration

## SSH application

## CIPHERL application

> :eyes: Security check will be done at init, before allowing a new node, and as well after any local `ssh` application restart.

### Configuration parameter list

Below parameter can be set in `sys.config` for `cipherl` application key entry.

| Option | Type | Default | Since | Description | 
| ---: | :---: | :---: | :---: | --- |
| [`add_host_key`](#add_host_key) | Boolean | false | 0.0.1 | Allow addition of new entries in `USERDIR/known_hosts` |
| [`hidden_node`](#hidden_node) | Boolean | false | 0.0.1 | Allow receive from an hidden node |
| [`local_node`](#local_node) | Boolean | false | 0.0.1 | Allow send and receive from local node |
| [`mod_passphrase`](#mod_passphrase) | Atom | | 0.0.1 | Module to be used for private key passphrase(s) |
| [`security_handler`](#security_handler) | Atom list | [] | 0.0.1 | List of security handlers to be added |
| [`system_dir`](#system_dir) | String | | | 0.0.1 | System directory where SSH private host key are stored |
| [`ssh_dir`](#ssh_dir) | Atom [`any`\|`sys`\|`user`] | `any` | 0.0.1 | SSH directories allowed to be used for keys |
| [`ssh_pubkey_alg`](#ssh_pubkey_alg) | Atom | /etc/ssh | 0.0.1 | SSH public algorithm used |
| [`ssh_sysdir_override`](#ssh_sysdir_override) | Boolean | false | 0.0.1 | SSH sysdir is allowed to be changed at runtime | 
| [`ssh_userdir_override`](#ssh_userdir_override) | Boolean | false | 0.0.1 | SSH userdir is allowed to be changed at runtime | 
| [`user_dir`](#user_dir) | String | /home/*LOCALUSER*/.ssh | | 0.0.1 | User directory where SSH private key are stored |

### `add_host_key`

If enabled (true), `cipherl` will add new entries in `USERDIR/known_hosts` for nodes allowed to connect (i.e verified).

If disabled (false), only nodes with host already recorded in `USERDIR/known_hosts` will be authorized. This imply to manage `USERDIR/known_hosts` manually. 

> :warning: if `add_host_key=false`, remind to add all valid hosts , in particular if your Erlang network use distribution to fallback nodes that could be easily forgotten.

> :bulb: `add_host_key=true` could be used in *learning mode* at beginning to create `USERDIR/known_hosts`, then switched off for production. Files created **should** be however verified manually after that.

### `hidden_node`

If enabled (true), `cipherl` will allow hidden node.

If disabled (false), hidden nodes will not be authorized, even if authentication challenge is valid. 

### `local_node`

If enabled (true), local node will be allowed to send and receive encrypted messages to/from itself.

> :eyes: : `local_node=true` can be used only if identity of (a valid) node is not important.

If disabled (false), local node will not be allowed to send or decrypt message to/from itself.

> :eyes: if `local_node=false`, it is mainly a security from use of `cipherl` functions by a (even valid) remote node at local node via `rpc`. 

> :bulb: Application using `cipherl` can/should also manage nodes allowed to send all or part of messages, as sending node is part of `cipherl_msg`.

### `mod_passphrase`

Module to be used for private key(s) passphrase storage.

> :eyes: Passphrase module avoid to pass sensitive information in configuration or Erlang VM start arguments.

> :bulb: See also [Security](https://github.com/crownedgrouse/cipherl/wiki/3-Security#private-key-passphrase)

> :brain: Remind to add your module as part of your release.

### `security_handler`

List of security handler(s) to be added to gen_event `cipherl_event` at start. Handlers in this list are considered mandatory and **must** be present at each security check, otherwise `cipherl` will stop.

Checksum of module will also be checked at each security check and **must** be the same than the one at start, otherwise cipherl will stop. This to protect from any attempt to silently change it at run-time. The only way to update is to restart `cipherl` with new handlers, this event is traced in logs at level `alert`.

> :bulb: Handler(s) can be added later by other application(s), but will be considered optional. Removing them will not raise a security issue.

> :eyes: See [security event list]() and [example]().

### `system_dir`

Directory holding the server's files. [See Erlang documentation](https://www.erlang.org/doc/man/ssh_file.html#SYSDIR).

### `ssh_dir`

Tell `cipherl` what SSH directory to be used for private key selection: SYSDIR `sys`, USERDIR `user` or both `any`. 

By default (`ssh_dir=any`), `cipherl` will first look for private key into USERDIR, then SYSDIR if not found.

### `ssh_pubkey_alg`

### `ssh_sysdir_override`

If enabled (true), ssh configuration option SYSDIR is allowed to be changed at runtime.

> :exclamation: it is strongly discouraged as it could be a hijack attempt to let a node use another private key.

If disabled (false), ssh configuration option SYSDIR is not allowed to be changed at runtime.

> :warning: If disabled (false), detection of SSH directory change will raise a security issue at level **emergency**, erase `cipherl` configuration in Beam memory and stop `cipherl` application.

> :bulb: reference is stored at init and check is done at ssh application (re)start.

### `ssh_userdir_override`

Same than `ssh_sysdir_override` but for ssh USERDIR directory.

### `user_dir`

Directory holding the user's files. [See Erlang documentation](https://www.erlang.org/doc/man/ssh_file.html#USERDIR).




