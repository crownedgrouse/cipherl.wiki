# Usage

## Send messages

`cipherl` is exporting functions with same name and use than `erlang` module : 

* `send/2`
* `send/3`
* `send_after/2`
* `send_after/3`
* `send_nosuspend/2`
* `send_nosuspend/3`

Return is the same than Erlang's ones, except if an error occurs. In such case `{cipherl_error, ReasonAtom}` is returned.

Possible reasons and associated atoms for message sending : 

* `unknown_node` : Node where recipient process should be is not known by `cipherl`.
* `disabled_node` : Node where message must be sent is disabled for security reason.
* `pending_node` : Node is not already confirmed to be secure, as a challenge is running and not answered at this time.
* `failing_cipher` : `cipherl` could not cipher the message (either crypt or sign).
* `denied` : Message is not allowed to be sent (mainly `{cipherl_error, ...}`).

## Using ! to send

If you want to use usual message sending operator `!`, a function to create `cipherl_msg` is available.

* `cipher/2`
   * Argument 1: Node where payload will be sent
   * Argument 2: Payload to be crypt with public key of Node, and signed

⚠️ As this function return same errors than above, a check of return value SHOULD be done before sending, otherwise recipient can involuntarily receive a `cipherl_error` tuple, and maybe misunderstand or crash.

```erlang
% 
case cipherl:cipher(Node, MyPayload) of
         {cipherl_error, _} ->  % Treat error
                                  ...
                                ;
         X -> Node ! X
end

```

## Receive messages

A `cipherl` message is a record named `cipherl_msg`. It is a message like any message, but containing the (supposed) sender node, a payload and a signature.

```erlang
-record(cipherl_msg, {node :: atom(), payload :: <<>> , signed :: <<>>}).

receive 
     CipherMsg when is_record(CipherMsg, cipherl_msg) 
         -> case cipherl:decipher(CipherMsg) of
                 {cipherl_error, Reason} ->  ... % Treat error
                                             ;
                 Msg -> ... % Treat real message
            end 
end.
```
> 🧠  `cipherl` is returning `{cipherl_error, ...}` as `{error, ...}` could be a valid message from sender ... This to avoid any confusion (See also `decipher/2` for exception instead error tuple). 

> ⚠️  Be aware that trying to send a `{cipherl_error, ...}` message via `cipherl` will be refused with error `denied`, this to avoid a sender to voluntarily create exception or crash at recipient side.

Possible reasons and associated atoms for message received : 

* `failing_decipher` : `cipherl` could not decipher the message (either decrypt or signature verification failed).
* `nonce_error` : Nonce is smaller than the last known value for node.

Functions to be used to treat received message (1st argument : the `cipherl_msg`) : 

* `decipher/1` : Recommanded function. Uncrypt **and** verify that sender node is the signer.

`decipher(#cipherl_msg{}) -> any().` 

* `decipher/2` : Same than decipher/1, but with second argument a boolean for error returned as a tuple (true) or exception raised on error (false).

`decipher(#cipherl_msg{}, boolean()) -> any() | no_return().`

* `verify/1` : Verify only if signature is valid. Return `true` (valid signature) or `false` (invalid signature).

`verify(#cipherl_msg{}) -> boolean().`

* `decrypt/1` : **For debugging purpose only, use it at your own risk and not in Production !**. Decrypt only the payload, but do not verify signature. ***This function will be available only by compiling project with macro `debug` (i.e compile option `erlc -Ddebug ...`)***, and a warning raised for any use. If your code use it, you should take care of this macro either.

`decrypt(#cipherl_msg{}) -> any().`

### Check sender node

Cipherl message is containing (supposed) sender node. Once signature verified, sender node is verified. 

Be aware that `rpc` module is part of Erlang kernel and cannot be removed from an application release. So any authorized node can use `cipherl`, remotely, on your node and so, cipherl messages coming with local node and signature.

***It is up to you to accept, or not, crypted messages coming from local node.***

Note: an application config option `local_node` set to `true` is mandatory to allow this. Be aware that default is `false` and `cipherl` will refuse to send and decrypt messages of local node in such case (error `disabled_node`).
                 