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
| [`ssh_dir`](#ssh_dir) | Atom [`any`\|`sys`\|`user`] | `any` | 0.0.1 | SSH directories allowed to be used for keys |
| [`ssh_sysdir_override`](#ssh_sysdir_override) | Boolean | false | 0.0.1 | SSH sysdir is allowed to be set in ssh config | 
| [`ssh_userdir_override`](#ssh_userdir_override) | Boolean | false | 0.0.1 | SSH userdir is allowed to be set in ssh config | 

### `add_host_key`

If enabled (true), `cipherl` will add new entries in `USERDIR/known_hosts` for nodes allowed to connect (i.e verified).

If disabled (false), only nodes with host already recorded in `USERDIR/known_hosts` will be authorized. This imply to manage `USERDIR/known_hosts` manually. 

Note: if `add_host_key=false`, remind to add all valid hosts , in particular if your Erlang network use distribution to fallback nodes that could be easily forgotten.

### `hidden_node`

### `local_node`

### `mod_passphrase`

### `ssh_dir`

### `ssh_sysdir_override`

### `ssh_userdir_override`





