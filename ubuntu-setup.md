(tested with 14.04.1 LTS)

## root user tab

```bash
ssh root@aaa.bbb.ccc.ddd

export DEBIAN_FRONTEND=noninteractive
apt-get -qq -y update && apt-get -qq -y dist-upgrade

adduser cowboy --gecos '' && adduser cowboy sudo
sudo -u cowboy mkdir ~/.ssh
cp ~/.ssh/authorized_keys ~cowboy/.ssh/
chown cowboy:cowboy ~cowboy/.ssh/authorized_keys

sed -i.bak -r 's/^(PermitRootLogin) .*/\1 no/;s/#(PasswordAuthentication) yes/\1 no/;$a\\nUseDNS no\nAllowUsers cowboy' /etc/ssh/sshd_config
reload ssh
```

## normal user tab

```bash
ssh aaa.bbb.ccc.ddd

sudo date # If this works, root tab can be closed.

bash -c "$(curl -fsSL https://bit.ly/cowboy-dotfiles)" && source ~/.bashrc
```

## CRITICALLY IMPORTANT NOTE

Ensure backed-up `.ssh/authorized_keys` are copied back into `~/.ssh/` before closing all tabs!

Test by sshing to the server in a new tab. If you can log in, the key is where it needs to be, and existing tabs may be closed safely.

### reference

<https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04>