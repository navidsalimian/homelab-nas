# Backup server

Stores the backups that computers send with restic. **It is add-only:** a computer can add and read
its own backups but can't delete them, so malware on that computer can't either.

- [Check that it works](#check-that-it-works)
- [Set it up from scratch](#set-it-up-from-scratch)
- [Add a computer](#add-a-computer)
- [Change a computer's password](#change-a-computers-password)
- [Remove an old encryption password](#remove-an-old-encryption-password)
- [Renew the certificate](#renew-the-certificate)
- [After reinstalling the NAS](#after-reinstalling-the-nas)
- [Deleting old backups](#deleting-old-backups)
- [When something goes wrong](#when-something-goes-wrong)

| Item | Value |
|---|---|
| Program | Debian's `restic-rest-server` 0.13.0, service and user `restic-rest-server` |
| Address | `https://192.168.1.11:8000` |
| Settings | `/etc/default/restic-rest-server` (Debian's original: `/root/restic-rest-server.default.bak`) |
| Logins, certificate | `/etc/restic-rest-server/`: `users.htpasswd`, `cert.pem`, `key.pem` |
| Extra limits | `/etc/systemd/system/restic-rest-server.service.d/local.conf` |
| Backups | `/mnt/mergerfs/backups/<login>` |
| Certificate expires | 2036-12-24 |

| Login | Computer | Passwords in Bitwarden |
|---|---|---|
| `navid-pc` | Navid-PC | Entry `192.168.1.98 - Navid-PC` |

## Check that it works

```
systemctl is-active restic-rest-server
sudo journalctl -u restic-rest-server -n 15 --no-pager
sudo du -sh /mnt/mergerfs/backups/*
```

Expect `active`, and lines saying that authentication, private repositories and TLS are enabled.

## Set it up from scratch

**1. Install.** The service won't start until step 4 sets a backup folder:

```
sudo apt update && sudo apt install -y restic restic-rest-server
```

**2. Create the folders.** `nas` can't open them, so the shared folders can't reach the backups:

```
sudo install -d -o root -g root -m 711 /mnt/mergerfs/backups
sudo install -d -o restic-rest-server -g restic-rest-server -m 700 /mnt/mergerfs/backups/navid-pc
```

**3. Create the certificate and the login.** Use the password in Bitwarden, or generate one there
first. Expect `SAVED`:

```
sudo install -d -m 755 /etc/restic-rest-server
sudo openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 3650 -subj "/CN=NAS backup" -addext "subjectAltName=IP:192.168.1.11" -keyout /etc/restic-rest-server/key.pem -out /etc/restic-rest-server/cert.pem
```

```
{ read -rs -p 'Backup server password for navid-pc: ' PW; echo
  SALT=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 22)
  if [ ${#PW} -eq 48 ]; then
    printf '%s' "$PW" | perl -e '$p=<STDIN>; print "navid-pc:", crypt($p, "\$2b\$10\$".$ARGV[0]), "\n"' "$SALT" | sudo tee /etc/restic-rest-server/users.htpasswd >/dev/null && echo SAVED
  else echo "NOT SAVED: got ${#PW} characters, expected 48"; fi
  unset PW SALT; }
```

```
cd /etc/restic-rest-server && sudo chown root:restic-rest-server key.pem users.htpasswd && sudo chmod 640 key.pem users.htpasswd && sudo chmod 644 cert.pem; cd
```

**4. Write the settings:**

```
sudo cp -n /etc/default/restic-rest-server /root/restic-rest-server.default.bak
sudo tee /etc/default/restic-rest-server >/dev/null <<'EOF'
LISTEN=:8000
BACKUP_DIR=/mnt/mergerfs/backups
ARGS="--htpasswd-file /etc/restic-rest-server/users.htpasswd --append-only --private-repos --tls --tls-cert /etc/restic-rest-server/cert.pem --tls-key /etc/restic-rest-server/key.pem"
EOF
sudo mkdir -p /etc/systemd/system/restic-rest-server.service.d
sudo tee /etc/systemd/system/restic-rest-server.service.d/local.conf >/dev/null <<'EOF'
[Unit]
RequiresMountsFor=/mnt/mergerfs/backups/navid-pc

[Service]
ProtectSystem=strict
ReadWritePaths=/mnt/mergerfs/backups/navid-pc
EOF
```

- `--append-only`: refuses deletions. **Never remove this.**
- `--private-repos`: each login can reach only the folder with its own name.
- `--tls`: encrypts the connection.
- `RequiresMountsFor`: waits for the disk pool, so backups never land on the system disk.
- `ReadWritePaths`: the server can write nowhere else.

**5. Start it:**

```
sudo systemctl daemon-reload
sudo systemctl enable --now restic-rest-server
```

**6. Test from the computer.** Without a login, expect `401`:

```
scp nas@192.168.1.11:/etc/restic-rest-server/cert.pem /tmp/nas-cert.pem
curl -s -o /dev/null -w '%{http_code}\n' --cacert /tmp/nas-cert.pem https://192.168.1.11:8000/navid-pc/config
rm /tmp/nas-cert.pem
```

Then set up restic on the computer (for Navid-PC: `navid-pc`, `docs/restic.md`). **Test that deleting
is refused:** make a small backup, run `forget latest`, and expect `403 Forbidden`.

## Add a computer

Replace `NEW-PC` in the first line. The login and the folder must have the same name:

```
NAME=NEW-PC
sudo install -d -o restic-rest-server -g restic-rest-server -m 700 "/mnt/mergerfs/backups/$NAME"
{ read -rs -p "Backup server password for $NAME: " PW; echo
  SALT=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 22)
  if [ ${#PW} -eq 48 ]; then
    printf '%s' "$PW" | perl -e '$p=<STDIN>; print $ARGV[1], ":", crypt($p, "\$2b\$10\$".$ARGV[0]), "\n"' "$SALT" "$NAME" | sudo tee -a /etc/restic-rest-server/users.htpasswd >/dev/null && echo SAVED
  else echo "NOT SAVED: got ${#PW} characters, expected 48"; fi
  unset PW SALT; }
echo "ReadWritePaths=/mnt/mergerfs/backups/$NAME" | sudo tee -a /etc/systemd/system/restic-rest-server.service.d/local.conf
sudo systemctl daemon-reload && sudo systemctl restart restic-rest-server
```

Each computer gets its own login **and** its own encryption password. Add it to the table at the top.

## Change a computer's password

Generate it and save it in Bitwarden first. This replaces only that computer's line. Expect `SAVED`:

```
NAME=navid-pc
{ read -rs -p "New backup server password for $NAME: " PW; echo
  SALT=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 22)
  if [ ${#PW} -eq 48 ]; then
    LINE=$(printf '%s' "$PW" | perl -e '$p=<STDIN>; print $ARGV[1], ":", crypt($p, "\$2b\$10\$".$ARGV[0])' "$SALT" "$NAME")
    sudo sed -i "s|^$NAME:.*|$LINE|" /etc/restic-rest-server/users.htpasswd && echo SAVED
  else echo "NOT SAVED: got ${#PW} characters, expected 48"; fi
  unset PW SALT LINE; }
sudo chown root:restic-rest-server /etc/restic-rest-server/users.htpasswd
sudo chmod 640 /etc/restic-rest-server/users.htpasswd
sudo systemctl restart restic-rest-server
```

Backups from that computer fail until it has the new password too.

## Remove an old encryption password

The computer can add a new encryption password but can't remove the old one, so that is done here.
**Check first that the computer works with the new password.** Both commands ask for the new one:

```
sudo -u restic-rest-server restic --no-cache -r /mnt/mergerfs/backups/navid-pc key list
sudo -u restic-rest-server restic --no-cache -r /mnt/mergerfs/backups/navid-pc key remove OLD_ID
```

The `*` marks the password you just used. Remove the other one.

## Renew the certificate

```
sudo openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 3650 -subj "/CN=NAS backup" -addext "subjectAltName=IP:192.168.1.11" -keyout /etc/restic-rest-server/key.pem -out /etc/restic-rest-server/cert.pem
cd /etc/restic-rest-server && sudo chown root:restic-rest-server key.pem && sudo chmod 640 key.pem && sudo chmod 644 cert.pem; cd
sudo systemctl restart restic-rest-server
openssl x509 -in /etc/restic-rest-server/cert.pem -noout -enddate
```

Then copy it to **every** computer (for Navid-PC: `navid-pc`, `docs/restic.md`, "Renew the
certificate"). Their backups fail until then. Update the expiry date in both repos.

If the NAS ever gets another address, renew the certificate with the new one in `subjectAltName`.

## After reinstalling the NAS

The backups are on the data disks, so they survive. Mount the pool first, then:

1. Do the whole of [Set it up from scratch](#set-it-up-from-scratch), with the password from Bitwarden.
2. The service user may have a different number on the new system. Give it the files again:

   ```
   sudo chown -R restic-rest-server:restic-rest-server /mnt/mergerfs/backups/navid-pc
   sudo systemctl restart restic-rest-server
   ```

3. Copy the new certificate to the computers.

## Deleting old backups

**Not set up yet: nothing is deleted.** When it is, keep to these rules:

- It runs here, never from the computers.
- Use time-based rules (`--keep-within...`). With count-based ones, malware could add fake backups
  until the real ones are pushed out.
- SnapRAID skips its nightly sync at 500 deleted files. Navid-PC stores backups in 64 MB files to stay
  well below that.

## When something goes wrong

| You see | Do this |
|---|---|
| The service isn't running | `sudo journalctl -u restic-rest-server -n 30 --no-pager` |
| It failed at startup, mentioning a folder or `NAMESPACE` | The pool isn't mounted, or a folder in `local.conf` doesn't exist |
| `permission denied` in the log | Check owners: `sudo ls -la /mnt/mergerfs/backups /etc/restic-rest-server` and compare with the setup steps |
| Computers get `401` | Wrong password on the computer, or [change it](#change-a-computers-password) |
| Computers get `403` when deleting | Intended |
