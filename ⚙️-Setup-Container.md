`.dockero` config file syntax.

Run `dockero setup .` to execute setup process.


### Basic

```ini
[default]
name = mydebian
image = debian:latest
command = echo hello from debian

[volumes]
env = /opt/mydebian:/workspace
port = "8080:80
```

### Full


```ini
[default]
name = mydebian
image = debian:latest
command = echo hello from debian
restart_policy = always | on-failure | unless-stopped

[volumes]
env = /opt/mydebian:/workspace
port = 8080:80

[user]
name = root
gid = 1000
```