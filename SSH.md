# SSH
**Author:** Modified by Elliott Abe, Originally written by Takafumi Arakaki

## Key-based login

It is highly recommended you create SSH key to login for security and ease of access. Computer logins are typically as follows: `USER@COMPUTERNAME.biology.washington.edu`.

### UNIX-like OSes

In UNIX-like systems like Linux, Mac OS, Linux-on-Windows, etc., you can create SSH key by:

```sh
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Then run `cat ~/.ssh/id_rsa.pub` and send its output to admin

```console
$ cat ~/.ssh/id_rsa.pub
ssh-rsa VERY-VERY-LONG-STRING== YOUR@EMAIL
```

For more info, you can start from:
https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

#### For admin

Create `~/.ssh` for the `$NEWUSER` and append his/her `id_rsa.pub` to `~/.ssh/authorized_keys` by:

```
sudo -u $NEWUSER --set-home -- sh -cxe 'mkdir ~/.ssh; chmod 700 ~/.ssh; touch ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'
sudo $EDITOR /home/$NEWUSER/.ssh/authorized_keys
```
Things to check: home folder, .ssh, and authorized keys need to be owned by the user AND the user’s group (each user is in a group of their own). Check this with ls -la

If the public key sent by the user is in SSH 2 format (RFC4716; starts with `---- BEGIN SSH2 PUBLIC KEY ----`), use `ssh-keygen -i -f ORIGINAL_KEY >> ~/.ssh/authorized_keys` to convert it into the OpenSSH format.

### PuTTY on Windows

Maybe this helps (checkout "Generating OpenSSH-compatible Keys for Use with PuTTY" section):
https://www.digitalocean.com/community/tutorials/how-to-create-ssh-keys-with-putty-to-connect-to-a-vps

