## `~/.ssh/config` 設定範例

```conf
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 100

Host 192.168.50.108
    HostName 192.168.50.108
    User git
    IdentityFile /Users/wujidadi/.ssh/id_rsa.mygit
    IdentitiesOnly yes

Host 125.229.125.133
    HostName 125.229.125.133
    Port 108
    User git
    IdentityFile /Users/wujidadi/.ssh/id_rsa.mygit
    IdentitiesOnly yes
```