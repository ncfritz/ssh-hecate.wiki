Hecate's privision sub-command is responsible for seeding Consul with a user's public key.  This command will generate a 2048 bit RSA key pair, if an existing key pair does not exist for the user, and store the private and public keys at `~/.ssh/id_rsa` and `~/.ssh/id_rsa.pub`, respectively.  If a key pair exists locally, the existing public key will be uploaded.  The user can force generation and upload of a new key pair by specifying the `--overwrite` flag.  If a public key exists remotely, the provision command will fail.

## Help
```
usage: hecate provision [-h] [--overwrite]

optional arguments:
  -h, --help   show this help message and exit
  --overwrite  Overwrite the existing value if present in Consul
```

## Options
* `--overwrite` - generates a new SSH key pair and overwrites any existing public key stored in Consul

## Provision a New Key
```
pinky:bin ncfritz$ hecate provision
Generating SSH key pair...
Public key uploaded successfully... user ncfritz is now provisioned for host pinky.local
Please allow approximately 3 hours for public key propagation
```

## Re-Provision an Existing Key
Delete the current key from Consul
```
pinky:bin ncfritz$ ./hecate delete --user ncfritz --force
Deleting key at: ssh/authorized_keys/ncfritz/pinky.local
```

Provision the key in Consul.  **NOTE:** Since an existing SSH key pair is found for the user, a new key pair will not be generated - the existing public key will be uploaded.  It is possible to generate a new local SSH key pair and upload the resulting public key by specifying the `--overwrite` flag.
```
pinky:bin ncfritz$ hecate provision
Public key uploaded successfully... user ncfritz is now provisioned for host pinky.local
Please allow approximately 3 hours for public key propagation
```