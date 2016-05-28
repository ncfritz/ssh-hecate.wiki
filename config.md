Hecate config is sourced from three locations and is overlaid as each locations is processed:

1. `/usr/local/hecate/etc/config.json`
2. `~/.hecate/config.json`
3. Command line arguments
  1. `-consul-host CONSUL_HOST, -ch CONSUL_HOST`
  2. `--consul-port CONSUL_PORT, -cp CONSUL_PORT`
  3. `--consul-token CONSUL_TOKEN, -ct CONSUL_TOKEN`
  4. `--consul-data-center CONSUL_DATA_CENTER, -cd CONSUL_DATA_CENTER`
  5. `--consul-verify-ssl, -cv`

On-disk config is stored in JSON format as follows:

```
{
    "consul_host": "10.20.115.20", 
    "consul_port": 8600, 
    "consul_token": "7022ab08-734e-4324-9b9a-324cb0ebbfa9",
    "consul_dc": "dc1",
    "consul_verify_ssl": true
}
```

All configuration is optional, however, Hecate requires a `consul_host` and a `consul_port` to operate properly.  By default these values are not set.

```
usage: hecate config [-h] [--global] [--edit]

optional arguments:
  -h, --help    show this help message and exit
  --global, -g  Global configuration
  --edit, -e    Edit configuration
```