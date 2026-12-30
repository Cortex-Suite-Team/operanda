# Operanda Administration Guide

**Version 0.1.26 · English**

This guide is for the person who installs and maintains a self-hosted Operanda instance. For organizing a company, inviting employees and assigning work, see the [User Guide](../user-guide/USER_GUIDE.md).

The administration console and the server have different jobs. Use the console for accounts, organizations, email and sign-in settings. Use the supplied deployment scripts for installation, infrastructure configuration, updates and recovery.

## Contents

- [Install Operanda](#install-operanda)
- [Open the administration console](#open-the-administration-console)
- [Manage users and organizations](#manage-users-and-organizations)
- [Configure email and authentication](#configure-email-and-authentication)
- [Check the system](#check-the-system)
- [Set up backups](#set-up-backups)
- [Update or roll back](#update-or-roll-back)
- [Restore a backup](#restore-a-backup)
- [Troubleshooting](#troubleshooting)

## Install Operanda

### 1. Prepare the server

You need:

- A Linux x86-64 server, Docker Engine, the Docker Compose plugin, Python 3, OpenSSL and curl.
- A server account with sudo access, a domain pointing to the server and available HTTP/HTTPS ports (80 and 443).
- A matching TLS certificate chain and unencrypted private key. Obtain these before installation.
- Your administrator's IP address or network in CIDR notation, for example `192.0.2.10/32`.
- An SMTP service: hostname, port, username, password, permitted sender address and an inbox you can check.

The bundled configuration runs Operanda with its own PostgreSQL, Redis, RabbitMQ and background services. Do not install a second copy over an existing Operanda project or its volumes.

Google sign-in is optional. A Cortex Suite installation is not required.

### 2. Download and install

Obtain the versioned Linux distribution archive and its matching SHA-256 checksum from the [Releases page](https://github.com/Cortex-Suite-Team/operanda/releases) or your authorized distribution source. These instructions describe version 0.1.26; check which release is available before downloading. Use the distribution archive, not GitHub's automatically generated source ZIP or tarball.

Put both files in the same directory. The example below uses the 0.1.26 package name; `REVISION` stands for the 12-character revision in the actual filename:

```sh
sha256sum -c operanda-0.1.26-REVISION-linux-x86_64.tar.gz.sha256
tar -xzf operanda-0.1.26-REVISION-linux-x86_64.tar.gz
cd operanda-0.1.26-REVISION
tar -xzf operanda-*-deploy.tar.gz
cd deploy
sudo sh install.sh ..
```

Stop if a checksum fails. Keep the extracted release manifest, checksums, deployment archive and image archive together. For another version, substitute its actual filenames and directory.

The installer asks for the domain, TLS files, administrator network, SMTP settings and optional Google credentials. It creates secrets, verifies the package, loads the image, starts the services and applies migrations. Accept the offer to create a system administrator account. Check your inbox when the installer sends its test message. When asked, give the path of the public backup certificate so that updates from the console can take encrypted backups; see [Install the updater](#install-the-updater).

If setup stops, correct the reported error and rerun the same installation command. Do not delete volumes to retry. Once installation is complete, use `configure.sh` rather than `install.sh` to change settings.

### 3. Check your new installation

- Open the displayed HTTPS address.
- Sign in to `/admin/` from the allowed administrator network.
- Verify that a test email actually arrives.
- Create a separate ordinary product account (through registration, if enabled, or through the administrator). Confirm its email.
- Sign in as that account, create an organization and follow the User Guide to complete a test assignment.
- Set up and test a backup before onboarding real users.

The system administrator account is not automatically appointed to a working position. Keep it separate from everyday employee accounts.

## Open the administration console

Open `https://your-domain.example/admin/` from the IP/network allowed at installation. Use your active system administrator account (Staff and System administrator access).

| Section | What you can do |
| --- | --- |
| Dashboard | Check version, registered users, organizations and available status information |
| Users | Create and find accounts, change access, send verification or password reset emails |
| Organizations | Manage organizations, tenants and organization-level permissions |
| Email | Configure SMTP and send a test message |
| Authentication | Control public registration and Google sign-in |
| System | View version, public URL and supplied documentation |
| Updates | See the installed and available version, check for updates and install an update |
| Backups | View available backup status; perform actual backup and restore on the server |

The screenshots below are from a synthetic demonstration instance. The example email addresses and organizations are fictional. Some images were captured on an earlier version of the console; follow the instructions for 0.1.26.

Organization Administration in the main application is not system administrator access. Give people only the access they need.

## Manage users and organizations

### Create an account or resolve a login problem

1. Open **Users**. Click **Create user** for a new account, enter the email and password, then save. The account receives a verification email.
2. To locate an existing account, use **Find by exact email**, then **Search**. Open **Edit**.
3. Check that the account is Active and that its email has been verified. Use **Send email verification** if needed, or **Send password reset** to let the user choose a new password.
4. If the person has no personal login email, an administrator can use **Change password**. Do not use a shared position mailbox as a personal login or reset address.

![User accounts in the administration console](screenshots/users.png)

If public registration is closed, the administrator can create an account, or the organization administrator can invite a prepared person through the main application. These are distinct from assigning a person to a position.

Use **Block** to disable an account; review its organizational assignments and outstanding work separately. Do not delete an account just because a person has left a position. Deletion may be blocked by protected references. Never remove your own administrator access.

### Manage organizations and access

Open **Organizations**. Search by name and open the organization. You can change its name, description and time zone, and manage explicit permissions for a selected user.

![Organizations and tenants](screenshots/organizations.png)

Grant only the relevant organization permissions:

| Permission | Purpose |
| --- | --- |
| Administration | Manage people, appointments and organization-level permissions |
| Organization Design | Design the structure and positions |
| Process Design | Design and publish processes |

A grant is not an appointment. To let someone perform work or issue assignments, appoint them to an appropriate position in the main application's Organization Designer or Users section. See the [User Guide](../user-guide/USER_GUIDE.md#add-and-connect-people).

A **tenant** is the ownership and access boundary for one or more organizations. The console allows you to create a tenant, choose its owner and add organizations. Deactivating a tenant suspends access; it does not delete its data. Changing the owner does not replace existing explicit organization grants or appointments.

Deletion is allowed only where the product's reference checks permit it. Do not bypass those checks through direct database commands.

## Configure email and authentication

### Set up or change SMTP

Open **Email**, enter your provider's SMTP server, port, transport security, username, sender and password, and click **Save**. Use the security mode required by your provider: commonly STARTTLS on port 587 or SSL on port 465.

![Email configuration; demonstration SMTP values are not production settings](screenshots/email.png)

Click **Send a test email**, enter an inbox you can read and check that the message arrives. SMTP acceptance means the server accepted the message, not that it reached the recipient's inbox.

Leave the password field blank to keep the stored password. Enter a replacement to change it. Select **Clear SMTP password** only when you intend to remove it. Secrets are not displayed back to you.

The settings are shared by the web application and background services. Saving them does not require a container restart and ordinary updates preserve them.

### Email and device notifications

People turn on email and device notifications for themselves in **Profile → Notifications**. Both are off by default. You provide three things: working SMTP, `OPERANDA_PUBLIC_URL` set to the HTTPS address of the instance, and outgoing HTTPS from the server to the browser push services listed in the operations guide. The `notifier` service sends these copies separately from the execution of tasks.

If a person reports missing notifications, run `external_notifications status` in the app container and look at the reasons. It shows no addresses or task content.


### Choose registration and sign-in options

Open **Authentication**:

- **Allow public registration**: enable for self-service registration; disable for an invitation-only instance.
- To enable Google sign-in, enter the client ID and secret of your Google web application and save. Register this exact callback with your Google OAuth client, using your own domain:

```text
https://your-domain.example/accounts/google/login/callback/
```

- To disable Google, use **Disable Google OAuth and clear credentials** and save.

Test Google sign-in in a browser. A configured client is not evidence of a successful login. SMTP is still needed for invitations, email verification and password recovery.

### Change server-level settings

Domain, certificates, administrator IP/network and infrastructure settings are server operations. From your existing deployment directory, use:

```sh
sudo sh configure.sh
```

The configuration script reloads the application services and runs an SMTP test. It retains the existing database, media and encryption keys. For application settings previously saved in the console, accept the default **No** when asked whether to replace those settings, unless you explicitly intend to overwrite them with the CLI values.

Keep a copy of the deployment configuration and keys. Restrict access to the administrator network rather than exposing the console to every internet address.

## Check the system

Run the following commands from the installed `deploy` directory as a server administrator. The examples use a root shell or a user with appropriate Docker and file permissions. Substitute your actual domain and filesystem paths.

```sh
sh healthcheck.sh https://your-domain.example
docker compose -f compose.prod.yaml --env-file prod.env ps
docker compose -f compose.prod.yaml --env-file prod.env logs --since 1h app worker beat nginx
```

The health script checks the public `/health/` endpoint. A healthy web endpoint does not prove that email, background tasks or backups work.

Check the Compose services if work stops progressing. Monitor free disk space, memory, the health endpoint and recent backups; arrange an alert if a check fails. The browser's Backups section may show **Unknown / not checked**. Verify backup files and recovery on the server instead.

Do not share logs containing private information or credentials. Use the installed deployment's commands rather than globally stopping or pruning Docker on a shared host.

## Set up backups

Backups cover the database and uploaded media. Both are encrypted. They do **not** contain all the keys needed to recover your installation.

### 1. Create a backup encryption key pair

On a trusted machine with OpenSSL, using the supplied script:

```sh
sh backup-keygen.sh /secure/operanda-backup-keys
```

The script creates:

- `backup-recipient.pem`: public certificate. Copy this to the Operanda server.
- `backup-private.pem`: private decryption key. Keep it offline or in a secure location separate from the server and backup storage. Do not copy it to the live server for normal backup operations.

Also securely preserve the installed `secrets/` directory, separately from the data backups. In particular, the original `pii_encryption_keys` and `pii_index_keys` are required to recover encrypted identity information and email lookup. Keep the original `django_secret_key` if existing sessions must survive recovery; without it, users need to sign in again. Preserve relevant deployment and TLS configuration separately.

Never regenerate missing encryption keys as a substitute for the originals when restoring an existing database.

### 2. Make and verify a backup

From the installed deployment directory, with the required server permissions:

```sh
export OPERANDA_BACKUP_CERT=/secure/backup-recipient.pem
export OPERANDA_BACKUP_DIR=/srv/operanda-backups
export OPERANDA_BACKUP_KEEP_DAYS=30
sh backup.sh manual
```

Use your actual certificate and destination paths. The script reports the new timestamped backup directory. Inside it, check:

```sh
sha256sum -c SHA256SUMS
```

A successful backup contains `db.dump.cms`, `media.tar.cms`, `manifest.json` and `SHA256SUMS`. Check every checksum and keep the manifest with the encrypted files.

Schedule the same backup operation daily using cron or systemd on the host, with the correct working directory and environment variables. Retention defaults to 30 days and cannot exceed 30 days through the supplied script. Keep a protected copy in separate storage; manage its retention as well. A backup stored only on the production disk does not protect against loss of that disk.

Periodically restore a backup in a separate project. A checksum proves file integrity, not that you can recover the application.

## Update or roll back

From version 0.1.21, a system administrator updates Operanda from the administration console. A small host component, the **updater**, does the server-side work. Install it once per server, as described below; after that, no shell access is needed for routine updates.

### How updates work

- Once a day, and when an administrator clicks **Check for updates**, the updater reads the public release channel of `Cortex-Suite-Team/operanda` on GitHub. It considers only published releases that carry a signed `release.json`. Unsigned, altered, draft, pre-release and older releases are ignored. A release that requires an intermediate version first is shown as blocked.
- When a newer version is available, every active system administrator sees a notice in the notification center and at the top of the console, including administrators without an organization assignment. The notification links to **Admin → Updates**; reading it does not mark it read for anyone else. Any system administrator can start the update; no coordination is needed.
- An update is an operation of the instance, not of a browser session. If several administrators click at the same time, exactly one update runs, and all of them see the same progress, who started it and the result. The update continues if the initiator signs out or closes the browser.
- The updater runs these stages: download; signature and checksum verification; pre-flight checks (free space, configuration, image and migrations); maintenance mode; encrypted backup; installation of the new deployment files; database migration; restart; health checks. During maintenance, which usually lasts a few minutes, visitors see an "Operanda is being updated" page, and the console reconnects automatically.
- After a successful update, the notice disappears for all administrators, and **Admin → Updates** and **System** show the new version.
- Your settings, data, uploaded files, secrets, TLS files and administrator network are preserved. Keep local changes only in the supported places below; the updater replaces the supplied deployment files.

| Local customization | Where to put it |
| --- | --- |
| Extra Compose settings (for example, attaching nginx to another network) | `deploy/compose.override.yaml` |
| Extra nginx directives inside the Operanda server block (for example, `set_real_ip_from`) | `deploy/nginx/local.d/*.conf` |
| Administrator network | `deploy/nginx/admin-allow.conf`, written by `install.sh` and `configure.sh` |

The supplied scripts and the updater include `compose.override.yaml` automatically. When you run `docker compose ... up` yourself, add `-f compose.override.yaml` after `-f compose.prod.yaml`; otherwise the containers are recreated without your settings.

If a supplied deployment file was edited by hand, the update stops at the pre-flight checks and names the file. Move the change to one of these places, restore the supplied file, and start the update again.

### Install the updater

New installations: `install.sh` installs the updater at the end of setup and asks for the public backup certificate, `backup-recipient.pem`. The updater needs this certificate because it takes an encrypted backup before every update; see [Set up backups](#set-up-backups). If you skipped that step, run the command below from the installed `deploy` directory:

```sh
sudo python3 updater.py install --backup-cert /secure/backup-recipient.pem --backup-dir /srv/operanda/backups
```

**Existing installations of 0.1.20 or earlier:** perform the first update to 0.1.21 or later from the server. This one-time update also installs the updater. Then:

1. Download and verify the 0.1.26 distribution, then unpack it into a separate directory as in [Download and install](#2-download-and-install). Do not unpack it over the installed `deploy` directory.
2. Move any local change of supplied deployment files into `compose.override.yaml` or `nginx/local.d/` as described above.
3. Make and verify an encrypted backup, as in [Set up backups](#set-up-backups).
4. From any directory, run the new release's updater against the **installed** deployment directory. Use your actual paths:

```sh
sudo python3 /path/to/operanda-0.1.26-REVISION/deploy/updater.py \
  --deploy-dir /srv/operanda/deploy bootstrap \
  --release /path/to/operanda-0.1.26-REVISION \
  --backup-cert /secure/backup-recipient.pem \
  --backup-dir /srv/operanda/backups
```

`bootstrap` performs the same checks, encrypted backup, migration, health check and automatic rollback as a console update. It then installs the updater's systemd units: `operanda-updater-PROJECT.path`, `operanda-updater-PROJECT.service` and `operanda-update-check-PROJECT.timer`. `PROJECT` is the `OPERANDA_PROJECT` value from `prod.env`, `operanda` by default. Later versions are installed from the console.

**Limitation.** A console update replaces the application, not the updater's systemd units. If a later release changes the units, run `sudo python3 updater.py install --backup-cert CERT --backup-dir DIR` from the new release kit once; the release notes will say so.

The updater's own settings are in `deploy/updater.conf` (root only). Its state and log are in `deploy/state/updater/`. To see the current state, run these commands from the installed `deploy` directory:

```sh
sudo python3 updater.py status
sudo tail -n 50 state/updater/updater.log
```

### Update from the console

1. Make sure a recent verified backup exists and that a maintenance window of a few minutes is acceptable.
2. Open **Admin → Updates**. Read the release notes of the available version.
3. Confirm that Operanda will be unavailable for a few minutes, then click **Update to X.Y.Z**.
4. Keep the page open, or come back later. Any system administrator can follow the progress.
5. After success, check sign-in, one email, and a representative task.

**Check for updates** asks the updater to read the release channel immediately. If the channel cannot be reached, for example because of a GitHub rate limit, the page says that the check failed. A failed check does not mean that no update exists; the next automatic check retries.

### If an update fails

The console shows the failed stage and the reason to all administrators.

- **Failure before the new files are installed** (download, verification, pre-flight checks, backup): the instance is unchanged. Operanda restarts on the previous version.
- **Failure after installation, when no migration of the new version has been applied:** the updater restores the previous deployment files, `prod.env` and image automatically, and Operanda runs the previous version again.

In both cases, fix the reported cause (for example, free disk space), then click **Update** again.

- **Failure after database migrations of the new version were applied:** automatic rollback is not safe. Operanda **stays in maintenance**, and the console shows "Update failed: the instance needs recovery". Recover as follows:
  1. Read `state/updater/updater.log` and the deployment output to find the cause.
  2. Bring the private backup key from its offline location. Restore the pre-update backup together with the previous image; the backup path is shown in the console and in `state/predeploy-backup`:

     ```sh
     sudo sh rollback.sh --restore /secure/backup-private.pem
     ```

  3. Remove the private key from the server. Check sign-in and data. Data written after the pre-update backup is lost; because the instance was in maintenance, normally nothing is lost.
  4. When the cause is fixed, or a corrected release is published, start the update again from the console.

If the server or the updater stops during an update, the updater resumes on the next start: it confirms a completed installation or applies the rules above. Never delete `state/deploy.lock` or the files in `state/updater/` while an update is running.

### Update manually

You can still update from the server, for example on a host without the updater. From the installed `deploy` directory, with a verified backup and the backup variables set:

```sh
sudo sh deploy.sh /path/to/unpacked-new-release
```

Manual and console updates share one lock, so only one of them can run at a time. Do not run the first-install command against an existing instance. Do not delete volumes, and do not overwrite `prod.env` or `secrets/` with fresh defaults.

### Roll back

If the earlier application image is compatible with the current database schema, return to the previously recorded image:

```sh
sudo sh rollback.sh
```

Do not assume that an older image can read a database after a migration. If the database must also be restored, use `rollback.sh --restore` with the pre-update backup, or follow [Restore a backup](#restore-a-backup). An in-place restore replaces current data: changes made after the selected backup are lost.

## Restore a backup

Test recovery in an isolated deployment first. Use a separate copy of the deployment directory with a distinct `OPERANDA_PROJECT`, non-conflicting ports, independent service credentials, the appropriate image version and the original personal-data keyrings. Do not use the production database or volumes.

### 1. Decrypt on a trusted recovery machine

Verify the encrypted backup checksums before decryption. Use a protected temporary directory on a secure filesystem, preferably RAM-backed, with restricted access. The following commands run on the machine that has the private backup key, not on the ordinary production server:

```sh
cd /path/to/encrypted-backup
sha256sum -c SHA256SUMS
umask 077
mkdir -p /run/operanda-recovery
for f in db.dump media.tar; do
  openssl cms -decrypt -binary -inform DER \
    -in "$f.cms" -inkey /secure/backup-private.pem \
    -out "/run/operanda-recovery/$f"
done
cp manifest.json /run/operanda-recovery/
```

Stop on any verification or decryption failure. If restoration runs on a different host, transfer only the decrypted recovery files through a secure channel to an equally protected temporary location. Keep the private key separate.

### 2. Restore into the isolated project

From the isolated deployment directory, with the correct configuration and original keyrings in place:

```sh
sh restore.sh /run/operanda-recovery --decrypted
```

The script refuses a fresh restore into an existing database volume. It restores the database and media, runs migrations, and runs the file/reference verification command. It does not automatically start the restored application's worker, beat or nginx services.

Inspect the output, check the restored data and resolve missing-file or key errors before relying on it. Reapply any authorized deletions made after the backup date before allowing the restored instance to send mail or webhooks. Use an isolated mail receiver or otherwise prevent outbound deliveries during recovery testing. Remove the decrypted temporary files after recovery.

### 3. Recover a live instance only when necessary

A live restore is destructive. First prevent new requests and background work, preserve a fresh backup of the current state if possible, and confirm the intended project, target application version and backup date.

The deliberate replacement command is:

```sh
sh restore.sh /run/operanda-recovery --decrypted --in-place --yes
```

Run it only from the intended live deployment directory after the preceding checks. It stops application services, replaces the database and media, migrates and verifies the restored files. Review the restored data, reapply authorized deletions and verify configuration before resuming services:

```sh
docker compose -f compose.prod.yaml --env-file prod.env up -d --wait app worker beat nginx
```

Check the health endpoint, login and normal task execution. Document which backup was restored and which later changes were lost. Dispose of all decrypted recovery copies securely.

## Troubleshooting

| Problem | First action |
| --- | --- |
| Admin page is forbidden | Confirm your source IP/network is allowed and your account has system administrator access. |
| Installation stops | Read the reported error; check Docker, available ports, DNS, TLS files and package checksums. Retry the same install command. |
| Verification or invitation email is missing | In Admin → Email, verify SMTP settings, sender permissions and actual inbox delivery; check spam. Then resend the relevant email. |
| Google login fails | Check the client ID, secret and exact HTTPS callback, and try a real sign-in. |
| A user can sign in but cannot issue tasks | Check organization access, the person's appointment, selected position and assignment authority in the main application. |
| Tasks or notifications stop progressing | Check app, worker, beat, RabbitMQ and Redis status and recent logs. |
| The backup status is unknown | Check the host's backup job, encrypted files and checksums; perform a restore drill. |
| An update is not offered | Open Admin → Updates: check the last release check and its error. On the server, run `sudo python3 updater.py status` and check that the updater timer is active (`systemctl status operanda-update-check-PROJECT.timer`). |
| Updates says the host updater is not installed | Install it once, see [Install the updater](#install-the-updater). |
| An update fails | Read the reason in Admin → Updates and `state/updater/updater.log`. Fix the cause and retry. If the instance needs recovery, follow [If an update fails](#if-an-update-fails). |

For normal operations, use the application and the supplied deployment tools. Do not edit task states, permission tables or encrypted identity records directly in PostgreSQL.
