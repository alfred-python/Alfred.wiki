# Alfred Wiki

## How Alfred Works
Alfred words by sending seemingly legitimate login requests to Instagram albeit with proxies to avoid getting blocked from the site. Alfred then asseses the return data in order to determine whether the account was logged in, failed, needs two factor authentication, invalid username or the account cannot be accessed (too many login attempts).

## Usage
At the most basic level Alfred requires only a username to attack as he can use a default wordlist of around 20 common passwords. Alfred can be extended to attack a long wordlist of many username and passwords with periodic delays as to run over extended periods of time. 

### Single user with default wordlist;
This will change Alfred to single mode, set the username to <username> you wish to attack and finally `run` will ready Alfred and since no passlist was specified he will use the default list.
- `set mode single`
- `set user <username>`
- `run`

### Combo Attack Over Time With Specific Proxylist
Set Alfred to combo mode, set the combolist with file to combos (username:password text file). Set the proxylist to a specific one and the delay to 2 seconds. And since a large amount of accounts are used we do not want to see all the failed attempts so turn off verbose.   
- `set mode combo`
- `set combolist <combolist>`
- `set proxylist <proxylist path>`
- `set delay 2`
- `set verbose false`
- `run`


