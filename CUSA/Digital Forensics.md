
### Acquistion
-------
* before collection, do i have right to search or seize?
* Not all are owned by company, like BYOD devices, emp ownes, in admissable
* at crime scene, how is it, if comp is on, how, if off how. how youll deal?
* **Think the oder of volility**
* start with anything short  cache->ram->system files->routing tables.
* Remotely logged devices.
* Physical data, like network topology, comp-> switch
* backup cds etc like backup server 
* if windows registery -> HKLM (mem dump)

### Forensics Tools
-----
* special ways
* incase,FTK,Slute toolkit ( suits for forensic analy, collec)
* **Incase**
	* built in pathways/workflows
* FTK
	* similar
	* consumer end
* Sluet toolkit 
	* opensource
 * Now which one, depends on the orgnization.
* Most likely incase/FTK, corpotate dependent
* Hardware
	* RAID stuff, like more hdds sdd memeory cards etch, so to store and analysis
* Forensic workstation should be Offline, isolated

### Memory Acquisition
----
* Live Acquisition
* Crashdump
	* mini dump, before crashes
* Hybernation file
	* when sleep, sleep files
* Page file
* what too find
	* process
	* hashes
	* crypto files
	* rgeistery keys
	* cache fikes
	* strings

### Disk Image Acquisition
-----
* After low vol, now high
* Can be done on any disk hard drive-> memory card
* 3 types
	* live
		* capture while sys running, lets say encrypted by running so lil chance
	* static by shut down
		*  some malware can detect shutdown and obsfuc
	* static power off
		* all of sudden so no malware knows 
		* can corrupt
* Which?
	* if time - live
	* then static
* Physical
	*  Bit by bit
		* Time taking
	* Logical
		* file to file
		* lets say if deleted marked no recovery
		* **when deleted, file is not deleted just marker to file is deleted.**
* Write Blocker
	* this blocks any write.
	* hardware of software
	* mostly use hardware.
* Imaging Utilities
	* How to copy imaging?
	* different tools diff file types
	* .dd common (disk duplication)
###### dd
* Command line tool
* command : `dd if=/dev/sda of=/mnt/flashdrive/evidence.dd`

### Hashing
----
* Just a digital fingerprint, a cryptographic function
* Standard- SHA-2 (512/256 hash)
* Used - MD5 (128 bit- collision) like same fingerprint
* windows - certutil, fciv
* FIM- software, reviews hashs

### Timeline Generation
---
* acqua -> hashed
* have to track what happend 
* attahck -> how? what happended etc.
* what ghappend - when happened - who happemned*
* contruction the attack

### Carving
---
* hdd,sdd are divided into sectors, largefile sep into sector 
* sector size like 4096/cluster.
* can be liner or any space
* a master file table, has location for all clusters
* windows- NTFS
* when deleted remove index in mft
* when removed, index is freed as (slack) open index pointer-slack
* Scalpel -cmd tool.

### Chain of custody (COC)
----
* who collected where when, who's passed into
* bag and tag.
* lets say you take that, you log.
* devices need ot be in ESD bags no data is courrpt, like outside frequincy black (faraday block)
* sometimes months so log , we know where is it
* need to store , if magnetic so do not out near magnets and stuff.
* can be a lottttt so confused so log and organize.
* Metadata- yy-mm-dd-dd:hh:mm , what is in, why is imp
* where- temp,humid, mosit, like evidenc lockup.


