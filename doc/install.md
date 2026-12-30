# Install NetScope on Ubuntu Server

The Ubuntu Server 26.04 LTS package includes the backend and the built web
interface. The installer configures PostgreSQL, Nginx, HTTPS, the systemd
service and the encrypted credential vault. The server needs internet access to
download Ubuntu and Python packages. The web interface and installation
commands support English and Polish.

## Select the installer language

Run `sudo ./install.sh` or `sudo ./update.sh` in a terminal to choose English
or Polish. The default follows `LC_ALL`, `LC_MESSAGES` and `LANG` in that
order. Use `--lang en`
or `--lang pl` to select the language upfront. When `--lang` is absent, a
valid `NETSCOPE_INSTALLER_LANGUAGE` also selects the language if `sudo`
preserves the variable. Help and `--dry-run` skip the language prompt.
`sudo` and system tools use their own language settings.

## Check and unpack the package

Copy the package and its SHA-256 file to the same directory on the server.
Replace `VERSION` in the following commands with the version in the filenames.

```bash
release=netscope-VERSION
sha256sum -c "$release-ubuntu.tar.gz.sha256" &&
tar -xzf "$release-ubuntu.tar.gz" &&
cd "$release"
```

## Install and set up the owner account

Set `--host` to the DNS name or IPv4 address that people will use to open the
web interface. This example uses a self-signed certificate. For a certificate
issued by your organization, use `--tls provided` with `--certificate` and
`--private-key`. Use `--tls letsencrypt` with `--email` for a public DNS name
and allow inbound HTTP on port 80 for certificate validation.

```bash
sudo ./install.sh --lang en --mode fresh --host netscope.example.com --tls self-signed
```

Open the HTTPS address printed by the installer. To use English, choose it in
the language selector. Enter the setup code from the terminal, create the
owner account and set up two-factor authentication. Save the recovery codes.
If you need to retrieve the setup code before creating the account, run
`sudo netscope-admin setup-code`.

## Update an existing installation

Unpack the new release outside `/opt/netscope` and run the updater from the
unpacked release directory. The web interface is temporarily unavailable
while the update runs.

```bash
sudo ./update.sh --lang en
```

Enter and confirm the encrypted backup password before the updater stops
the service. The updater asks again if the password has fewer than 12
characters or the confirmation differs. Keep the password and the `.nsb`
archive. The updater prints its path when the update finishes. The default
directory is `/var/backups/netscope`.

If the installation already uses PostgreSQL, the updater keeps the current
database and keys. NetScope adds the device configuration backup table when
the backend starts. For installations still using SQLite, the updater
provisions local PostgreSQL and migrates the data.

After the update, run `sudo netscope-admin check`, sign in and open
**Administration → Configuration backups**.

To restore a backup on a new server, use the installer and enter the backup
password when prompted.

```bash
sudo ./install.sh --lang en --mode restore --backup /path/to/backup.nsb \
  --host netscope.example.com --tls self-signed
```

## Connect an AI provider

Open **Administration → AI providers** to enter this installation’s OpenAI or
Claude API key and model. The AI Investigator can also analyse a snapshot
locally. When you select a cloud provider for a question, review the data in
the preview and confirm the transfer to that provider.
[OpenAI API documentation](https://developers.openai.com/api/docs/guides/structured-outputs) · [Claude API documentation](https://platform.claude.com/docs/en/api/messages/create)
