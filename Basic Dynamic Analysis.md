
---
* Setup sandboxes and isolate environments


### Process monitor
---
Tool : Procmon.
Load the tool to check process,
filter the process by process name, pid ect
##### Process explorer
---

* Moniters the current runnin gprocess
* shows name, cpu suage  etc etc
* file>propertoes>image
	* shows path of the execut on disk.
	* verify - button checks if is microsoft signature verified
	* compare strings - check the image and memeory strings
	* Runs depends.exe - check DLLS imported during run time
### Regshot
---
* Compares registers after and before launcing

### Faking Network
---
* setting up ApateDNS and checking dns requests
* listen using netcat
* capttyure traffic using wireshark





## Dynamic analysis Process.
---
 * Running procmon and setting a filter on the malware executable name and clearing out all events just before running.
 * Starting Process Explorer.
 * Gathering a first snapshot of the registry using Regshot.
 * Setting up your virtual network to your liking using INetSim and ApateDNS.
 * Setting up network traffic logging using Wireshark

sample



* 
