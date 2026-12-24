# sh_scripts

#### SELINUX DISABLE CENTOS 6/7
```
curl -s https://raw.githubusercontent.com/Abomb777/sh_scripts/master/selinux.sh | bash -s --
```

#### DISABLE FIREWALLD CENTOS 6/7
```
curl -s https://raw.githubusercontent.com/Abomb777/sh_scripts/master/disable_firewalld.sh | bash -s --
```

#### INSTALL IPTABLES CENTOS 6/7
```
curl -s https://raw.githubusercontent.com/Abomb777/sh_scripts/master/install_iptables.sh | bash -s --
```


#### WINDOWS ENABLE AND START SSHD
```
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm 'https://raw.githubusercontent.com/Abomb777/sh_scripts/refs/heads/master/win10-11-enable-ssh.ps1' | iex"
```

```
irm 'https://raw.githubusercontent.com/Abomb777/sh_scripts/refs/heads/master/win10-11-enable-ssh.ps1' | iex
```