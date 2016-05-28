Hecate consists of two primary concepts:

1. Users
2. Public keys

The `list` command allows you to retrieve all users in the system, that is, all users who have a public key provisioned, as well as the public keys that a particular user has provisioned.

The default mode of operation for the `list` command is to list the public keys for the user who is running the command.

## Help
```
usage: hecate list [-h] [--type {users,keys}] [--user USER_NAME]

optional arguments:
  -h, --help            show this help message and exit
  --type {users,keys}, -t {users,keys}
                        The type of entity to list
  --user USER_NAME, -u USER_NAME
                        The user to list entities for, defaults to current
                        user
```
## Options
* `--type` - specify the type of entity to list.  Valid options are
  * `users` - this will list all users who have public keys provisioned
  * `keys` - this will list all public keys provisioned for the current user, or, if the `--user` flag is specified, will list all public keys provisioned for the specified user
* `--user` - override the user to list public keys for.  When specified with the `users` type, this option has no effect

## List Users
```
Pinky:bin ncfritz$ hecate list --type users
Found 1 user entries in Consul

ncfritz    
```

## List Keys for a user
```
Pinky:bin ncfritz$ hecate list --type keys --user ncfritz
Found 1 keys for user ncfritz in Consul

Pinky    
```