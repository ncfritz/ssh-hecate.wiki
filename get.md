Hecate's get sub-command will retrieve a SSH public key for the specified user and host.  The host is based on the value returned by Python's `socket.gethostname()` call.  If not specified, the host resolves to the hostname of the host the command is being run on.  Similarly, for the user, if not specified, the username defaults to the user running the command.  This command does not enforce any restrictions on retrieving keys for other users - any user can retrieve the public key for any other user - as the public keys are only used to verify authentication, not initiate it.

## Help
```
usage: hecate get [-h] [--user USER_NAME] [--host HOST_NAME]

optional arguments:
  -h, --help            show this help message and exit
  --user USER_NAME, -u USER_NAME
                        The user to get the public key for, defaults to
                        current user
  --host HOST_NAME, -uh HOST_NAME
                        The host to get the public key for, defaults to
                        current host
```

## Options
* `--user` - The user name to retrieve the public key for, defaults to the user running the command
* `--host` - The hostname to retrieve the key for, defaults to the current host

## Get a Key for a Specific User and Host
```
pinky:bin ncfritz$ ./hecate get --user ncfritz --host test.ncfritz.net

ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCqsEYvyF0HYKicHRAEspU1RM19fqi8Lh6wal+c8zQw8BCVDanKzRObEka2DkFLWtOMV4f6LgcmlKrWQR88wgsrKY6+Zg3Cssl4AuUIPhqbHIi8SxJ7A+Xrk25MYF0/M1EQ9lnzjXMqfcTnEU+0ElNO4nQO8b0GWYhBz828vgxlQv59PtA1t/e72gnavrn/5LM1wnA1SLCrwXU8oLXU4ImR+ksl4XJ5zeXOT8n2RtPNtc+ui8PO7uS1A+CnJl+jQFe5oQ1NSRgwKa+xLMuWLPmScqdKiE2fmZ2Uu4cttYMj317zI5omrG4o0rra+xvGQIkRi6gf27rNNJK0xPHs5gEL
```