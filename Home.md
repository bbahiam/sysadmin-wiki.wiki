# Add a user account
1. Get the new user umich uniqname and uid. To obtain the uid and other info run

    ```ldapsearch -x -D -W    -b'uid=<uniqname>,ou=People,dc=umich,dc=edu' -h ldap.umich.edu -p 389 -Z```

This will query the U of M directory for info on that uniqname.

2. Create a new zfs filesystem for the new user

```
    sudo zfs create spinners/home/<uniqname>
```

3. Create the user account with a random password

Generate a random password with

```
head -c 9 /dev/urandom | base64
```

Create the account

    ```sudo adduser <uniqname> --uid <uid> --ingroup a2srl```

Expire the password so that it has to be changed on the first login
    
    ```sudo passwd --expire <uniqname>```

Set the account to inactive if password is not changed within 3 days

    sudo chage -I 3 <uniqname>

 Add the user to extra groups. `ssh` is required for ssh access
    
    ```sudo adduser <uniqname> <group>```

4. Copy skeleton files and change ownership
    
    ```sudo cp -axr /etc/skel/ /home/<uniqname>```

    ```sudo chown -R <uniqname>:a2slr /home/<uniqname>```

5. Commit changes to `etckeeper`

    ```sudo etckeeper commit "Add user <uniqname>"```

6. Send an email to the new user informing that his/hers account was created. Include the password.

