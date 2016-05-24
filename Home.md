# Hecate
```
usage: hecate.py [-h] [--verbose] [--consul-host CONSUL_HOST]
                 [--consul-port CONSUL_PORT] [--consul-token CONSUL_TOKEN]
                 [--consul-data-center CONSUL_DATA_CENTER]
                 [--consul-verify-ssl]
                 {provision,list,get,delete,sync,config,daemon} ...

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         Be verbose
  --consul-host CONSUL_HOST, -ch CONSUL_HOST
                        The Consul host
  --consul-port CONSUL_PORT, -cp CONSUL_PORT
                        The Consul port
  --consul-token CONSUL_TOKEN, -ct CONSUL_TOKEN
                        The Consul authentication token
  --consul-data-center CONSUL_DATA_CENTER, -cd CONSUL_DATA_CENTER
                        The Consul data center
  --consul-verify-ssl, -cv
                        Verify SSL of Consul host

Valid commands:
  command

  {provision,list,get,delete,sync,config,daemon}
```