# Text Processing

## Reading files

```bash
cat file.txt
less file.txt
head -n 25 file.txt
tail file.txt
tail -f /var/log/messages
wc -l file.txt
```

## Searching with grep

```bash
grep "error" app.log
grep -i "error" app.log
grep -r "TODO" .
grep -n "main" *.py
grep -v "DEBUG" app.log
grep -c "404" access.log
```

Combine with pipes:

```bash
ps aux | grep nginx
history | grep ssh
journalctl -u sshd | tail -50
```

## Transforming with sed

```bash
sed 's/old/new/' file.txt
sed 's/old/new/g' file.txt
sed -i 's/old/new/g' file.txt
sed -n '5,10p' file.txt
```

## Quick column work with awk

```bash
awk '{print $1}' file.txt
awk -F: '{print $1}' /etc/passwd
awk '$3 > 100' data.txt
```

## Sort, unique, count

```bash
sort file.txt
sort -n file.txt
sort -u file.txt
uniq -c file.txt
sort access.log | uniq -c | sort -rn | head
```
