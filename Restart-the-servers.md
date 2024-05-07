# Restart
- Send a message on teams warning users in advance of a planned restart
- Log into the server and check for users that are using it. Run at least `who` and `top` to find open sessions and running processes. Try to contact the users that are running those processes
- Restart the server with `sudo shutdown -r`
- SSH back into the server. Troubleshooting: `ping`, and if it does not work get physical access to it
- Electra: check that all ZFS pools were imported with `zfs status`: bpool, rpool, and spinners
- Aurora: heck that all ZFS pools were imported with `zfs status`: bpool and rpool
- Troubleshooting: `zpool import -a` to import available pools
- Electra: check that GPUs are working with `nvidia-smi`

# Updating
- `apt update`: gets the most recent list of packages (programs) from the internet
- `apt upgrade`: updates "safe" packages (in the sense that the update will probably not do harm to the system)
- `apt dist-upgrade`: updates less "safe" packages
- `do-release-upgrade`: updates OS version