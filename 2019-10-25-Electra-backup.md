The backup is comprised of two identical packages containing:
- One 8TB external hard drive
- One 250GB SSD 

Backup 1                           | Backup 2
:---------------------------------:|:---------------------------------:
[[img/IMG_20191025_193325320.jpg]] | [[img/IMG_20191025_193503618.jpg]]

# Instructions to reproduce backup
## RAID array (data) backup

External HDs for backup were connected and mapped to /dev/sdc and /dev/sdd.

0. Set backup target to read-only

```
   # mount -o remount,ro /media/RAID1storage
``` 

1. Wipe factory partition tables on the new drives
```
  # sgdisk --zap-all /dev/sdc
  # sgdisk --zap-all /dev/sdd
```
2. Create new partitions
```
  # sgdisk -n1:1M: /dev/sdc
  # sgdisk -n1:1M: /dev/sdd
```
3. Format to XFS, to mirror the RAID format (
```
  # mkfs.xfs -f /dev/sdc1
  # mkfs.xfs -f /dev/sdd1
```
`-f` is needed because the disks came formatted from factory

4. Mounted new partition and create directories for replication
```
  # mount /dev/sdc1 /media/bk1
  # mount /dev/sdd1 /media/bk2
  # mkdir /media/bk1/RAID1storage
  # mkdir /media/bk2/RAID1storage
```

5. `dump` and `restore` the file system to both drives in parallel
```
  # nohup bash -c "xfsdump -l0 -J - /dev/sdb1 | tee >(xfsrestore -J - /media/bk1/RAID1storage/) >(xfsrestore -J - /media/bk2/RAID1storage/) >/dev/null" &
```

7. Audit backup using hashdeep

 Generate file hashes
```
   # cd /media && hashdeep -lr RAID1storage/ > ~/RAID1storage_hashdeep.txt &
```
 Audit backups and originial file system

``` 
   # cd /media/bk1 && hashdeep -j0 -vv -lark ~/RAID1storage_hashdeep.txt RAID1storage/ > ~/bk1_audit.txt &
   # cd /media/bk2 && hashdeep -j0 -vv -lark ~/RAID1storage_hashdeep.txt RAID1storage/ > ~/bk2_audit.txt &
   # cd /media && hashdeep -j0 -vv -lark ~/RAID1storage_hashdeep.txt RAID1storage/ > ~/RAID1storage_audit.txt &
```
