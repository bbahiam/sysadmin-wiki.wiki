This is a procedure on how to set up the GPU server L-188 Electra. The idea is to continuously update it to reflect all changes made to the system.

- [ ] Install Ubuntu on ZFSs using [this guide](https://github.com/zfsonlinux/zfs/wiki/Ubuntu-18.04-Root-on-ZFS)

    **HINT**: set-up the ssh server before the final reboot https://linux-audit.com/audit-and-harden-your-ssh-configuration/ https://medium.com/@jasonrigden/hardening-ssh-1bcb99cd4cef

- [ ] Take a snapshot before/after every step!
- [ ] Set up `ufw` firewall

- [ ] Set up hook for `apt` to create snapshots before installing new packages
TODO: use zfs-auto-snapshot
```
    # echo 'DPkg::Pre-Install-Pkgs {"/zfs-auto- -r rpool/ROOT/ubuntu@apt-get_$(date '+%Y-%m-%d-%H%M%S')";};' > /etc/apt/conf.d/snapshot
```

- [ ] Update system

    `# apt update && apt dist-upgrade`

- [ ] Set up `etckeeper`([1](https://wiki.archlinux.org/index.php/Etckeeper),[2](https://help.ubuntu.com/lts/serverguide/etckeeper.html),[3](https://www.digitalocean.com/community/tutorials/how-to-manage-etc-with-version-control-using-etckeeper-on-centos-7)).
      It tracks `/etc/` using `git`

- [ ] Install some basic packages
```
    apt install vim ipython ipython3
```

- [ ] Install [zfs-auto-snapshot](https://github.com/zfsonlinux/zfs-auto-snapshot)
```
    # apt install zfs-auto-snapshot
```
Possible alternative solutions to be considered are [sanoid](https://github.com/jimsalterjrs/sanoid), [zfsnap](https://github.com/zfsnap/zfsnap), [znapzend](https://github.com/oetiker/znapzend).

- [ ] Set up NVIDIA ecosystem based on 
      [this guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html).
      While following the guide:
    - **Always** use the *package manager* installation route.
    - **DO NOT** install from `.run` files, as it will make *a lot* harder to keep the system up to date.

    Test the installation.

- [ ] Install X:
    
```
    # apt install xorg
```

- [ ] Install [docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
- [ ] Install matlab
    
    Use a [matlab docker container!](https://www.mathworks.com/help/cloudcenter/ug/matlab-deep-learning-container-on-dgx.html)

Install `matlab-support` to create links to the matlab installation:
```
    # apt install matlab-support
```

- [ ] Install tensor flow