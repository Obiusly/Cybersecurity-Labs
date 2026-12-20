# Linux Fundamentals

**Cyber Security 101 · Parts 1, 2 and 3 completed**

## Review notes

| Task | Command | What to look for |
|---|---|---|
| Locate files | `pwd`, `ls -la` | Current directory, hidden files, owners and permissions |
| Search text | `grep -n 'error' app.log` | Matching lines and their line numbers |
| Check privileges | `id`, `sudo -l` | Group memberships and permitted administrative commands |
| Inspect resources | `top`, `free -h`, `df -h` | CPU activity, available RAM and filesystem capacity |
| Review scheduled work | `crontab -l` | Current user's scheduled jobs |

## Practical example from my Ubuntu Server lab

I used `ps aux | grep ssh` to look for the SSH server. The matching line belonged to the search command itself. I also observed an inactive SSH service with a socket listed as a trigger.

To repeat the check on Ubuntu, I would inspect three things separately.

```bash
pgrep -a -x sshd
systemctl status ssh.service
systemctl status ssh.socket
```

The first command looks for a process named exactly `sshd`. The next two show whether the service is running and whether systemd is listening on its behalf. With socket activation, a connection can start the service on demand.

[Original ASIR lab](https://github.com/Obiusly/IT-Infrastructure-Labs/tree/main/03-Linux-Administration) · [Back to portfolio](../README.md)
