
## Summary
For the user data, electra uses a ZFS pool called spinners. The disks are passed through the raid controller. In order to replace a faulty drive, follow these steps

- Create a passthrough for the new drive in the raid controller
- identify the new disk in /dev/disk/by-id
- Use zpool replace to replace the faulty disk in the pool

## Required knowledge
- SSH
- ZFS (our filesystem with software raid. It uses two commands: `zfs` and `zpool`). 

## Detailed instructions
All users must be logged out of the machine and no user jobs can be running

For safety, log in electra as root (you may need to copy your SSH pubkey to /root/.ssh/), export the ZFS pool and import it again without mounting any drives

```
# zpool export spinners
# zpool import -N spinners
```
```
# raid-controller-cli

Copyright (c) 2004-2018 Areca, Inc. All Rights Reserved.
Areca CLI, Version: 1.15.8, Arclib: 373, Date: May 29 2018( Linux )

 S  #   Name       Type             Interface
==================================================
[*] 1   ARC-1883   Raid Controller  PCI
==================================================

[...]

CLI> disk info
  # Enc# Slot#   ModelName                        Capacity  Usage
===============================================================================
  1  01  Slot#1  N.A.                                0.0GB  N.A.      
  2  01  Slot#2  N.A.                                0.0GB  N.A.      
  3  01  Slot#3  N.A.                                0.0GB  N.A.      
  4  01  Slot#4  N.A.                                0.0GB  N.A.      
  5  01  Slot#5  N.A.                                0.0GB  N.A.      
  6  01  Slot#6  N.A.                                0.0GB  N.A.      
  7  01  Slot#7  N.A.                                0.0GB  N.A.      
  8  01  Slot#8  N.A.                                0.0GB  N.A.      
  9  02  SLOT 01 Samsung SSD 860 EVO 1TB          1000.2GB  PassThroughDisk 
 10  02  SLOT 02 SEAGATE ST2000NX0433             2000.4GB  PassThroughDisk 
 11  02  SLOT 03 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 12  02  SLOT 04 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 13  02  SLOT 05 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 14  02  SLOT 06 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 15  02  SLOT 07 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 16  02  SLOT 08 SEAGATE ST2000NX0433             2000.4GB  Free      
 17  02  SLOT 09 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 18  02  SLOT 10 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 19  02  SLOT 11 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 20  02  SLOT 12 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 21  02  SLOT 13 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 22  02  SLOT 14 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 23  02  SLOT 15 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 24  02  SLOT 16 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 25  02  SLOT 17 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 26  02  SLOT 18 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 27  02  SLOT 19 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 28  02  SLOT 20 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 29  02  SLOT 21 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 30  02  SLOT 22 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 31  02  SLOT 23 SEAGATE ST2000NX0273             2000.4GB  PassThroughDisk 
 32  02  SLOT 24 N.A.                                0.0GB  N.A.      
 33  02  ESLOT01 N.A.                                0.0GB  N.A.      
 34  02  ESLOT02 N.A.                                0.0GB  N.A.      
 35  02  ESLOT03 N.A.                                0.0GB  N.A.      
 36  02  ESLOT04 N.A.                                0.0GB  N.A.      
===============================================================================
GuiErrMsg<0x00>: Success.
```

```
CLI> set password=0000
GuiErrMsg<0x00>: Success.

CLI> disk create drv=16
GuiErrMsg<0x00>: Success.
```

```
# dmesg
[ 1148.159843] scsi 0:0:0:2: Direct-Access     SEAGATE  ST2000NX0433     R001 PQ: 0 ANSI: 5
[ 1148.160267] sd 0:0:0:2: Attached scsi generic sg24 type 0
[ 1148.160299] sd 0:0:0:2: [sdx] 3907029168 512-byte logical blocks: (2.00 TB/1.82 TiB)
[ 1148.160323] sd 0:0:0:2: [sdx] Write Protect is off
[ 1148.160326] sd 0:0:0:2: [sdx] Mode Sense: cb 00 00 08
[ 1148.160364] sd 0:0:0:2: [sdx] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
[ 1148.170708] sd 0:0:0:2: [sdx] Attached SCSI disk
```

```
# ls -l /dev/disk/by-id | grep sdx
lrwxrwxrwx 1 root root  9 Dec 22 09:42 scsi-2001b4d20aeff5779 -> ../../sdx
```

```
# zpool replace spinners 840318357745693284 /dev/disk/by-id/scsi-2001b4d20aeff5779
# zpool status spinners
  pool: spinners
 state: DEGRADED
status: One or more devices is currently being resilvered.  The pool will
	continue to function, possibly in a degraded state.
action: Wait for the resilver to complete.
  scan: resilver in progress since Thu Dec 22 09:48:00 2022
	475M scanned out of 6.42T at 52.8M/s, 35h26m to go
	47.2M resilvered, 0.01% done
config:

	NAME                          STATE     READ WRITE CKSUM
	spinners                      DEGRADED     0     0     0
          [...]
	  mirror-3                    DEGRADED     0     0     0
	    replacing-0               DEGRADED     0     0     0
	      840318357745693284      UNAVAIL      0     0     0  was /dev/disk/by-id/scsi-2001b4d209eb1ef39-part1
	      scsi-2001b4d20aeff5779  ONLINE       0     0     0  (resilvering)
	    scsi-2001b4d207e2a6b97    ONLINE       0     0     0
	  mirror-4                    ONLINE       0     0     0
	 [...]
```