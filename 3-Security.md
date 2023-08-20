# Security

General security is based on the fact an attacker do not have access to private key and especially to passphase module (see hereafter).

**As for any security scheme, if a private key (and passphrase if any) is stolen, there is no more security.**

## RPC

***A sender node is not necessary originator node***

RPC is always available on Erlang nodes if distribution is enabled (kernel configuration `start_distribution = true`).

It is therefore impossible to avoid a node A to execute a `cipherl` function via rpc / erpc on node B, and message sent will be signed from node B with its valid signature. In such case, sending node will be the real sending node, even if originator is not this node.

However, `cipherl` will refuse, by default, any call to **its functions** (not other !) if initial caller is `rpc` or `erpc` unless configuration option `rpc_enabled=true` is set, but it is **strongly discouraged !**.

Even with `rpc_enabled=true`, `cipherl` will refuse a call to its functions if node linked to the rpc call is a pending node (a challenge is running).

> 👀 A rogue node cannot use rpc to answer to an authentication challenge as payload signature will not match supposed node.

## Shell

***Always use cipherl with a restricted shell !***

Why ? Because any remote shell could otherwise send message from a node using its signature.
This is required mainly to avoid any human attempts for fraud.

`cipherl` application come with a module callback `cipherl_rs` ("rs" for "restricted shell"). 

**It is strongly recommanded to use this one, or extend it with your own**.

`cipherl_rs` redirect sending functions `cipherl:xxxxx/y` to `erlang:xxxxx/y` equivalents. This imply that message sending is still allowed but unencrypted and not signed. It is up to your application to reject unciphered messages, or allow only some non sensitive messages.

This module also disable any access to disk (modules : `os`, `file`, `ftp`, `http*`, `gen_sctp` ...) and some functions (`open_port` ...) , this to avoid any attempt to steal (or read) private key by an attacker connected via a remode Erlang shell.

Erlang node must be started using `-stdlib restricted_shell cipherl_rs` (or your own restricted shell callback) to achieve this.

Note that `vm.args` in sample of project contains this start option.

**Removing restricted shell is a serious breach in security. You are aware. Do not blame `cipherl` if you do this...**

> :warning: Starting a node with `-noshell` **DOES NOT DISABLE START OF A SHELL FROM A REMOTE NODE** knowing the cookie. It does not help for security.

> 🧠 Config option `check_rs` (true by default) will check that a callback exists for restricted shell. Fatal at start if no callback found.

## Private key passphrase

***It is strongly recommanded to use private key(s) protected with a passphrase.***

Passphrase(s) must be stored in a compiled module with : 

* a behaviour `cipherl_passphrase`
* either debug infos removed from BEAM file, or debug infos crypted.

Module name must be provided in config to `cipherl` application, but if one of upper constraint is missing, `cipherl` application will fail to start.

> :brain: Do not forget to remove source code (at least for this module) from your release, otherwise security is useless. Adding `{include_src, false}.` in `relx.config` is the simplest way (but apply to all modules).

### `cipherl_passphrase` behavior
`cipherl_passphrase` is a very simple behavior requiring your module to export a `passwd/2` function receiving a public algorithm atom and an atom node name as arguments and returning a tuple as documented in [pubkey_passphrase_client_options()](https://www.erlang.org/doc/man/ssh_file.html#type-pubkey_passphrase_client_options), or empty list for no passphrase.

```erlang
-module(cipherl_passphrase).

-callback passwd(KeyType:: atom(), Node :: node()) -> 
    [] |
    {dsa_pass_phrase, PassPhrase :: string()} |
    {rsa_pass_phrase, PassPhrase :: string()} |
    {ecdsa_pass_phrase, PassPhrase :: string()}.
```
Example : 

```erlang
-module(mysecret).
-behavior(cipherl_passphrase).
-export([passwd/2]).

passwd(_, node1@myhost) -> {ecdsa_pass_phrase, "qsdq5454qsd4qdqd54q4dxZZZFFFD5555"};
passwd(_, _) -> [].
```

> :bulb: Returning an empty password will tell `cipherl` there is no password for such private key for node.

> :eyes: It is possible to create a single module including passwords for all nodes (easier but less safe), or on contrary create different modules, each including only required password for current node (safer but more complex to manage).

> :warning: As this module is sensitive, be careful to secure it and manage access to it.

> :-1: Using same passphrase for different private key is not a good idea in terms of security.

### Hardening passphrase module

Passphrase module is aimed to be used only at keystore init, then unloaded, before `cipherl_srv` start.

It is **strongly** recommended to take benefit of this to harden this module. Goal is to avoid later loading of it by a `rpc` command or manually from remote shell, in order to steal passphrase.

A good approach is to check if `cipherl_srv` is living at load time (see below example).

Stopping `cipherl_srv` will be logged at level notice, a security event `{cipherl_stopped, {Module, Reason}}` raised to handlers and, in case of a kill, will be restarted immediately by its supervisor.

```erlang
-on_load(onload/0).

% Your passphrase module here ...

onload() ->
case whereis(cipherl_srv) of
   X when is_pid(X) -> error ;
   undefined        -> ok
end.
```

> :bulb: Another supplementary way of hardening would to allow load of module only a few time after VM start (see below). But this would imply to reboot VM in case of (always possible) cipherl application crash (keystore process could not load passphrase module in such case, at restart by supervisor). Permanent fatal errors would then reboot VM anyway.

```erlang
onload() -> 
   {X,_}= erlang:statistics(wall_clock),
   case ((X / 1000) < 30) of % Limit load of module within 30 seconds after VM start
       false -> error;
       true -> ok
   end.
```

> :brain: Any other way can be imagined, let be creative ! Undocumented way is probably the best security.

### Provide passphrase module to `cipherl`

Module passphrase is to be given to `cipherl` using `mod_passphrase` configuration option.

:warning: `cipherl` will fail to start if : 

- Module is not found
- Module is not a `cipherl_passphrase` behavior
- Abstract code is available uncrypted (see hereafter [Hide or remove debug infos](#hide-or-remove-debug-infos))
- Module is sticky (i.e in a sticky directory)

> :eyes: Once password for current node is known and securely stored in a sensitive process, module will be unloaded before allowing any node to connect. Verification will be done that is still unloaded at time of security checks. 

> :rotating_light:  An emergency log and a security event `passphrase_unsafe` will be raise to security handlers if module is loaded after init.

> 🧠 Remind to not set this module in a sticky directory.

#### Hide or remove debug infos

Goal is to avoid an attacker to easily reconstruct source code of the module.

* Hide debug infos

Debug infos can be crypted by using a [`.erlang.crypt` file](https://www.erlang.org/doc/man/beam_lib.html#.erlang.crypt) in current directory or in `HOME` of current user, at compile time.

*Note : do not forget to add `.erlang.crypt` file to your `.gitignore` !!! ;>)*

Example for a module called `cipherl_pw` : 
```erlang
[{debug_info, des3_cbc, cipherl_pw, "qsdliLHJFlkdk$sdkukdKKUSDKSDDKSDKDG!#"}].
```

* Remove debug infos

Remove `+debug_info` to `erlc` options. 

- erlang.mk : by redefining `ERLC_OPTS`
- rebar3 : 

## Security handler(s)

Security handler(s) can be added to `cipherl` in order to let your own application(s) do necessary actions in case of security issue.

Handlers added **do not replace** actions done by `cipherl`.

### Security event list

| Event | Description | Action done by `cipherl` | Comment |
| :---  | :---        | :---                     | :--- |
| {`authenticated_node`, *Nodename*} | Node is authenticated after challenge| | |
| {`authorized_host`, *Host*} | Host was successfully added to known_hosts| | |
| {`cipherl_stopped`, {*Module*, *Reason*}} | `cipherl`application or part in supervision tree was stopped | Alert log | *Module* is the one where stop occured |
| {`config_change`, *Diff* } | `cipherl` configuration was changed since init | Warning log | *Diff* is list of `{key, value}` changed |
| {`node_timeout`, *Nodename* } | `cipherl` is not running on this node after timeout | Notice log | This is not always an issue (see FAQ). As unauthenticated nodes can be allowed to connect. |
| {`handler_missing`, *Handlers* } | Mandatory security handler(s) missing | Alert log | *Handlers* is list of mandatory handlers missing |
| {`hello_timeout`, *Nodename* } | `cipherl` is running on this node but did not answer to Hello after timeout | Warning log | This is abnormal |
| {`passphrase_unsafe`, *Procs* } | Passphrase module is abnormally loaded after init | Alert log + Notice log of possible process(es) using module + module unload | *Procs* is list of processes using module, if any, otherwise [] | 
| {`rogue_node`, *Nodename* } | Node considered rogue | Disconnect node and affect a random cookie to it + Notice log | See also [here](https://github.com/crownedgrouse/cipherl/wiki/3-Security#node-connection-strategy)|
| {`rpc_disabled`, { *Pid*, *ONode*, *DNode* }} | rpc/erpc is disabled but was tried to be used to apply a `cipherl` function | Warning log | *Pid* is local Pid that launched rpc, *ONode* is offending node, *DNode* is the expected destination node of discarded message |
| {`unauthenticated_node`, *Nodename*} | Node cannot be authenticated | | A failure while adding in known_hosts |
| {`unauthorized_host`, *Nodename* } | Host not authorized | | Come **after** a `rogue_node`event, as a reason |
| {`unauthorized_hidden`, *Nodename* } | Hidden node not authorized | | Come **after** a `rogue_node`event, as a reason |

### Security handler example
Below is an example of a private security handler for all or part of `cipherl` events.

```erlang
-module(my_sec_handler).
-behaviour(gen_event).

-export([init/1, handle_event/2, terminate/2]).

init(_Args) ->
    {ok, []}.

handle_event({rogue_node, N}, State) ->
    % Here your private additional actions on such event`
    % ...
    {ok, State};
handle_event(_, State) ->
    % Do nothing for other events
    {ok, State}.

terminate(_Args, _State) ->
    ok.
```

## Node connection strategy

It is strongly encouraged to configure Erlang Kernel with `{dist_auto_connect, once}`.
So that disconnected rogue nodes cannot reconnect automatically.
To allow a disconnected node to connect again, use : 

```erlang
net_kernel:connect_node('bob@acme').
```
Not using this Kernel configuration will allow rogue node to still connect afterthat, however no exchange of cipherl message will be allowed with.

## About algorithms

Be aware that some algorithms can be deprecated depending Erlang/OTP release used.
For instance SHA1 sign/verify for RSA and DSA are supported but disabled by default starting OTP 24.0.
See [ssh_app configuration](https://www.erlang.org/doc/man/ssh_app#configuration).

Some extra config for `ssh` is required in your `sys.config` to allowed disabled algorithms.

Example for SHA1 sign/verify for RSA: 
```erlang
{ssh, [{modify_algorithms, 
	  [{append, [{kex,['diffie-hellman-group1-sha1']}]}
	  ,{prepend, [{public_key,['ssh-rsa']}]}
	  ]
      }
      ]
}
```


