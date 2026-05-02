# Processes & Services

## What's running?

```bash
ps aux
ps aux | grep nginx
top
htop
pgrep -af sshd
```

## Killing processes

```bash
kill 1234
kill -9 1234
pkill firefox
killall -i nginx
```

## systemd services

```bash
systemctl status sshd
systemctl start sshd
systemctl stop sshd
systemctl restart sshd
systemctl reload sshd
systemctl enable sshd
systemctl disable sshd
systemctl list-units --type=service --state=running
```

## Logs

```bash
journalctl -u sshd
journalctl -u sshd -f
journalctl -u sshd --since "1 hour ago"
journalctl -p err -b
tail -f /var/log/messages
```

## Resource usage

```bash
free -h
uptime
vmstat 1 5
iostat -x 1
```
