```
usage: hecate delete [-h] [--user USER_NAME] [--host HOST_NAME] [--force]

optional arguments:
  -h, --help            show this help message and exit
  --user USER_NAME, -u USER_NAME
                        The user to delete the public key for, defaults to
                        current user
  --host HOST_NAME, -uh HOST_NAME
                        The host to delete the public key for, defaults to
                        current host, if not specified will completely remove
                        the user
  --force, -f           Force the operation, this will suppress the [y/N]
                        prompt
```