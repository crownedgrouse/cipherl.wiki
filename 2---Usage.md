# Usage

## Send messages

`cipherl` is exporting functions with same name and use than `erlang` module : 

* send/2
* send/3
* send_after/2
* send_after/3
* send_nosuspend/2
* send_nosuspend/3

Return is the same than Erlang's ones, except if an error occurs. In such case `{cipherl_error, ReasonAtom}` is returned.

Possible reasons and associated atoms : 

* `unknown_node` : Node where recipient process should be is not known by `cipherl`.
* `disabled_node` : Node where message must be sent is disabled for security reason.
* `pending_node` : Node is not already confirmed to be secure, as a challenge is running and not answered at this time.
* `failing_cipher` : `cipherl` could not cipher the message (either crypt or sign).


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
Note : `cipherl` is returning `{cipherl_error, ...}` as `{error, ...}` could be a valid message from sender ... This to avoid any confusion.