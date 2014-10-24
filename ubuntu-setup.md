(tested with 14.04.1 LTS)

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

## new terminal tab

```bash
ssh aaa.bbb.ccc.ddd
sudo date # this should work!

bash -c "$(curl -fsSL https://bit.ly/cowboy-dotfiles)" && source ~/.bashrc

# IMPORTANT: restore backed-up .ssh/authorized_keys!
# if you can log in in a new tab, root tab may be closed safely
```