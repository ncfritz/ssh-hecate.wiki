Hecate's daemon mode will run the synchronization process in a continuous loop every `X` seconds, where `X` is specified by `FREQUENCY + JITTER`.  This is the same mode of operation as running Hecate with Supervisord.  In this mode there is no process management, and the daemon process will run in the foreground.

== Help ==
```
usage: hecate daemon [-h] [--frequency FREQUENCY] [--jitter JITTER]

optional arguments:
  -h, --help            show this help message and exit
  --frequency FREQUENCY, -f FREQUENCY
                        How often to run the sync in seconds
  --jitter JITTER, -j JITTER
                        The amount to potentially jitter the frequency
```

== Options ==
* `--frequency` - the frequency to run the daemon, specified in seconds.  The actual run rate will be affected by the jitter as well.
* `--jitter` - the amount to jitter the run rate.  This serves as an upper bound for a randomly chosen number of seconds to offset each run.  This is meant to smooth load to the Consul fleet by randomizing the time that hosts will pull data.  i.e. prevent a fleet of hosts that initialized at the same time from browning out Consul.

 == Running the Daemon ==
When running the daemon, the process will not background itself.  This mode of operation is meant to provide the ability to easily debug and troubleshoot issues.  You won't see any activity when running the daemon until the initial sleep period had elapsed.  If you are running the daemon interactively, you will most likely want to turn on verbose output using `-v` or a variant.  **NOTE:** The daemon MUST be run as root.

```
Pinky:bin ncfritz$ sudo ./hecate -vvvv daemon
09:33:34 pinky.local hecate_get[2763] DEBUG Starting synchronization run - Frequency: 10800, Jitter: 1465
09:33:34 pinky.local hecate_get[2763] INFO Running exec_sync
09:33:34 pinky.local consul_utils[2763] INFO Loading global config.json from /usr/local/hecate/etc/config.json
09:33:34 pinky.local consul_utils[2763] INFO Loading user config.json from /var/root/.hecate/config.json
09:33:34 pinky.local consul_utils[2763] INFO Merging global config
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_dc] = dc1
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_host] = 10.0.0.115
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_port] = 8600
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_token] = 23f20b4b-ca08-4f2a-8edc-f6e6aff544d4
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_verify_ssl] = True
09:33:34 pinky.local consul_utils[2763] INFO Merging user config
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_verify_ssl] = False
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_host] = 10.10.15.23
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_dc] = local
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_token] = 88c94d8f-885b-40ec-ad50-b839d64f48ac
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_port] = 8675
09:33:34 pinky.local consul_utils[2763] INFO Merging command line arguments
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_host] = 10.10.15.23
09:33:34 pinky.local consul_utils[2763] DEBUG config[jitter] = 3600
09:33:34 pinky.local consul_utils[2763] DEBUG config[verbose] = 4
09:33:34 pinky.local consul_utils[2763] DEBUG config[all] = True
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_token] = 
09:33:34 pinky.local consul_utils[2763] DEBUG config[frequency] = 10800
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_dc] = local
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_verify_ssl] = False
09:33:34 pinky.local consul_utils[2763] DEBUG config[func] = <function exec_service at 0x109d05de8>
09:33:34 pinky.local consul_utils[2763] DEBUG config[consul_port] = 8500
09:33:34 pinky.local requests.packages.urllib3.connectionpool[2763] INFO Starting new HTTP connection (1): 192.168.0.10
```