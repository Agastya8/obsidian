
IOC - indicators of compromise

find the ioc and create new strategy in defence , threat hunting and risk analysis

----
* network sweeps.
* un standard ports.
* covert channels.
* new devices?
----
### Traffic spikes
---------
* doesn't have to be a bad thing
* maybe backup at night, spike in export.
* Maybe a DDOS.
* DRDOS - increase the bandwidth.
* amplification- icmp- tartget spoofs with sever ip and ping all devices all of em ping back to server
* slashdot- a regular web getting popular, simple dos
###### Mitigate
* Identify the pattern form logs and send to blackhole/sink hole.
* geo location to regulate the IPs.
* Reduce the timeout and cut the slower connections.
* caching  offload
* use third part ddos protection cloudfair

### Beaconing
----
* for attacker to have 2 way target beacons to c2s
* use DGA ( domian gen algo) or fast flux DNS so no blakclist of c2c
* maybe get metadata and profile
* jitter- a random delay, no constant time of becon
* sparse delivery - one day more ,one day less packets.
* Channels
	* IRC - group commn protocol
###### Mitigate
* intercept proxy - 

### Rouge devices
----
###### Mitigate 
* use certificates

* Network and host detection
* analyze network traffic
* IDP systems

### Scans and sweeps
----
One single machine Scan-fingerprint
multiple IPs- sweeping - footprinting

### Unregistered Ports
----
known - 01-1024
registered - 1024-49151
dynamic ports - rest 
* reverse shell - listen on attacker as outbound not mostly filtered
* shell- listen son target , inbounf firewall so not mosylu
