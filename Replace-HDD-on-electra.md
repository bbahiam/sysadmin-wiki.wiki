For the user data, electra uses a ZFS pool called spinners. The disks are passed through the raid controller. In order to replace a faulty drive, follow these steps

- Create a passthrough for the new drive in the raid controller
- identify the new disk in /dev/disk/by-id
- Use zpool replace to replace the faulty disk in the pool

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
	  mirror-0                    ONLINE       0     0     0
	    scsi-2001b4d201d7ed7a9    ONLINE       0     0     0
	    scsi-2001b4d20b8215acf    ONLINE       0     0     0
	  mirror-1                    ONLINE       0     0     0
	    scsi-2001b4d20c5b6c492    ONLINE       0     0     0
	    scsi-2001b4d208e0c31a3    ONLINE       0     0     0
	  mirror-2                    ONLINE       0     0     0
	    scsi-2001b4d20e1b69df3    ONLINE       0     0     0
	    scsi-2001b4d2034ffe1e1    ONLINE       0     0     0
	  mirror-3                    DEGRADED     0     0     0
	    replacing-0               DEGRADED     0     0     0
	      840318357745693284      UNAVAIL      0     0     0  was /dev/disk/by-id/scsi-2001b4d209eb1ef39-part1
	      scsi-2001b4d20aeff5779  ONLINE       0     0     0  (resilvering)
	    scsi-2001b4d207e2a6b97    ONLINE       0     0     0
	  mirror-4                    ONLINE       0     0     0
	    scsi-2001b4d206441b82e    ONLINE       0     0     0
	    scsi-2001b4d20dd280645    ONLINE       0     0     0
	  mirror-5                    ONLINE       0     0     0
	    scsi-2001b4d209d385da9    ONLINE       0     0     0
	    scsi-2001b4d20b6b29722    ONLINE       0     0     0
	  mirror-6                    ONLINE       0     0     0
	    scsi-2001b4d205f2a86d8    ONLINE       0     0     0
	    scsi-2001b4d20a3dcd727    ONLINE       0     0     0
	  mirror-7                    ONLINE       0     0     0
	    scsi-2001b4d2002614daa    ONLINE       0     0     0
	    scsi-2001b4d20d6ce8d81    ONLINE       0     0     0
	  mirror-8                    ONLINE       0     0     0
	    scsi-2001b4d20782136b8    ONLINE       0     0     0
	    scsi-2001b4d2069a65321    ONLINE       0     0     0
	  mirror-9                    ONLINE       0     0     0
	    scsi-2001b4d20b0fb3422    ONLINE       0     0     0
	    scsi-2001b4d206b53252e    ONLINE       0     0     0
	  mirror-10                   ONLINE       0     0     0
	    scsi-2001b4d2073e5a417    ONLINE       0     0     0
	    scsi-2001b4d205583c140    ONLINE       0     0     0
```