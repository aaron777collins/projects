# namecheap-safe-dns

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/namecheap-safe-dns)

## 📊 Project Details

- **Primary Language:** Python
- **Languages Used:** Python
- **License:** MIT License
- **Created:** December 28, 2026
- **Last Updated:** December 28, 2026

## 📝 About

# namecheap-safe-dns

A small command line tool for changing Namecheap DNS records without wiping the rest.

## Why

Namecheap's API has no "add one record" call. `namecheap.domains.dns.setHosts`
replaces every record on the domain with the list you send. Forget one and it is
gone: your mail records, your verification TXT records, every subdomain.

This tool makes every change the long way:

1. Reads all current records.
2. Saves them to a timestamped JSON backup.
3. Refuses if the name already exists (unless you pass `--replace`, which touches only that name).
4. Writes the full list plus your one change, keeping custom MX mail routing.
5. Reads the records back and compares them with what it sent.
6. If anything differs, writes the backup back and stops with an error.

It is one Python file with no dependencies beyond the standard library.

## Setup

1. In Namecheap, turn on API access (Profile > Tools > Namecheap API Access) and
   whitelist the public IP of the machine you will run this from
   (`curl -s https://api.ipify.org` shows it).
2. Save your key and username in `~/.config/namecheap/namecheap.env`, readable only by you:

   ```sh
   mkdir -p ~/.config/namecheap
   printf 'NAMECHEAP_API_KEY=...\nNAMECHEAP_USERNAME=...\n' > ~/.config/namecheap/namecheap.env
   chmod 600 ~/.config/namecheap/namecheap.env
   ```

   Environment variables with the same names work too. The key is never printed.
3. Put `namecheap` somewhere on your PATH.

## Use

```sh
namecheap domains                          # your domains and expiry dates
namecheap ns example.com                   # is the domain on Namecheap DNS?
namecheap hosts example.com                # list records (read only)
namecheap backup example.com               # save a backup now
namecheap dryrun example.com               # build the full setHosts call without sending it
namecheap add example.com blog A 203.0.113.10
namecheap add example.com blog A 203.0.113.11 --replace
namecheap remove example.com blog
```

A successful change prints the record counts before and after and the backup path:

```text
added A blog.example.com -> 203.0.113.10; 81 records before, 82 after; backup ~/.local/share/namecheap/backups/example.com-20260101-120000.json
```

## Settings

| Variable | Default | What it does |
| --- | --- | --- |
| `NAMECHEAP_ENV` | `~/.config/namecheap/namecheap.env` | Where the key and username are read from |
| `NAMECHEAP_BACKUP_DIR` | `~/.local/share/namecheap/backups` | Where backups are saved |
| `NAMECHEAP_CLIENT_IP` | looked up with api.ipify.org | The whitelisted IP to send with each call |

## Limits

- It handles A, AAAA, CNAME, TXT and existing MX records. It does not add MX records.
- It works only on domains that use Namecheap's own DNS, and refuses otherwise.
- Restoring a backup by hand means sending that JSON list through setHosts; there is no restore command yet.

## License

MIT

