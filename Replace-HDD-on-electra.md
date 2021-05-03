For the user data, electra uses a ZFS pool called spinners. The disks are passed through the raid controller. In order to replace a faulty drive, follow these steps

- Create a passthrough for the new drive in the raid controller
- identify the new disk in /dev/disk/by-id
- Use zpool replace to replace the faulty disk in the pool