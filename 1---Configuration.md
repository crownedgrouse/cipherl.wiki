# Configuration

## SSH application

## CIPHERL application

Note: Security check will be done at init, before allowing a new node, and as well after any local `ssh` application restart.

| Option | Type | Default | Since | Description | 
| ---: | :---: | :---: | :---: | --- |
| [`add_host_key`](#add_host_key) | Boolean | false | 0.0.1 | Allow addition of new entries in `USERDIR/known_hosts` |
| [`hidden_node`](#hidden_node) | Boolean | false | 0.0.1 | Allow receive from an hidden node |
| [`local_node`](#local_node) | Boolean | false | 0.0.1 | Allow send and receive from local node |
| [`mod_passphrase`](#mod_passphrase) | Atom | | 0.0.1 | Module to be used for private key passphrase(s) |
| [`security_handler`](#security_handler) | Atom list | [] | 0.0.1 | List of security handlers to be added |
| [`security_level`](#security_level) | Atom [`delegated`\|`weak`\|`light`\| `normal`\|`high`\|`paranoid`] | `high` | 0.0.1 | Security level |
| [`ssh_dir`](#ssh_dir) | Atom [`any`\|`sys`\|`user`] | `any` | 0.0.1 | SSH directories allowed to be used for keys |
| [`ssh_sysdir_override`](#ssh_sysdir_override) | Boolean | false | 0.0.1 | SSH sysdir is allowed to be changed at runtime | 
| [`ssh_userdir_override`](#ssh_userdir_override) | Boolean | false | 0.0.1 | SSH userdir is allowed to be changed at runtime | 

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

### `security_handler`

list of security handler(s) to be added to `cipherl`'s gen_event (see also [`security_level`](#security_level)).

### `security_level`

Level of security required among [`delegated`|`weak`|`light`|`normal`|`high`|`paranoid`]. Default to `high`.
Each level will cause different behavior on a security threat detection. 

| Security level | Error level | Disconnect rogue node | Disconnect all nodes |  Stop all app | Stop node |
| ---:           | :---:       | :---:                 | :---:                |  :---:        | :---:     |
| `delegated`    | notice      |   |   |   |   |
| `weak`         | warning     |   |   |   |   |
| `light`        | error       | X |   |   |   |
| `normal`       | critical    | X |   | X |   |
| `high`         | alert       | X | X | X |   |
| `paranoid`     | emergency   | X | X | X | X |

> :bulb: Level `weak` should not be used in production, please prefer level `delegated`, allowing your own security threat event handling.

> :warning: Level `delegated` require addition of at least one security handler to `cipherl`'s gen_event, otherwise `cipherl` will fail to start. See [`security_handler`](#security_handler).

### `ssh_dir`

Tell `cipherl` what SSH directory to be used for private key selection: SYSDIR `sys`, USERDIR `user` or both `any`. 

By default (`ssh_dir=any`), `cipherl` will first look for private key into USERDIR, then SYSDIR if not found.

### `ssh_sysdir_override`

If enabled (true), ssh configuration option SYSDIR is allowed to be changed at runtime.

> :exclamation: it is strongly discouraged as it could be a hijack attempt to let a node use another private key.

If disabled (false), ssh configuration option SYSDIR is not allowed to be changed at runtime.

> :warning: If disabled (false), detection of SSH directory change will raise a security issue at level **emergency**, erase `cipherl` configuration in Beam memory and stop `cipherl` application.

> :bulb: reference is stored at init and check is done at ssh application (re)start.

### `ssh_userdir_override`

Same than `ssh_sysdir_override` but for ssh USERDIR directory.




