# Add a user account
1. Get the new user umich uniqname and uid. To obtain the uid run

    `ssh <uniqname>@login-course.engin.umich.edu id -u`

2. Create a new zfs filesystem for the new user

    `sudo zfs create spinners/home/<uniqname>`

3. Create the user account

    `sudo adduser <uniqname> --uid <uid> --ingroup a2srl`

4. Delegate zfs permission to create snapshots

    `sudo zfs allow <uniqname> snapshot,rollback spinners/home/<uniqname>`


