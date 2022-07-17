# Tests

## Important to know

Common tests use a `-DTEST=1` compilation option that change `cipherl` code : 

* Rogue node is not disconnected but a log (info level) is raised instead: _"cipherl would have disconnect node xxx"_
* Messages are still sent to security handler (common test is using it to control behavior of cipherl)
* Compilation will raise a warning: _"Compiling specially for common tests. Do not use in production."_
* Application start will raise a log (warning level) : _"!!! Compiled for common tests. Do not use in production."_

Reason is to permit to stop node Bob during tests when Bob would have been disconnected by Alice.