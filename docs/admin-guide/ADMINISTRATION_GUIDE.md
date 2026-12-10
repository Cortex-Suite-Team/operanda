# Operanda Administration Guide

**Version 0.1.20 · English**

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

Obtain the versioned Linux distribution archive and its matching SHA-256 checksum from the [Releases page](https://github.com/Cortex-Suite-Team/operanda/releases) or your authorized distribution source. These instructions describe version 0.1.20; check which release is available before downloading. Use the distribution archive, not GitHub's automatically generated source ZIP or tarball.

Put both files in the same directory. The example below uses the 0.1.20 package name:

```sh
sha256sum -c operanda-0.1.20-a55c036fa0b9-linux-x86_64.tar.gz.sha256
tar -xzf operanda-0.1.20-a55c036fa0b9-linux-x86_64.tar.gz
cd operanda-0.1.20-a55c036fa0b9
tar -xzf operanda-*-deploy.tar.gz
cd deploy
sudo sh install.sh ..
```

Stop if a checksum fails. Keep the extracted release manifest, checksums, deployment archive and image archive together. For another version, substitute its actual filenames and directory.

The installer asks for the domain, TLS files, administrator network, SMTP settings and optional Google credentials. It creates secrets, verifies the package, loads the image, starts the services and applies migrations. Accept the offer to create a system administrator account. Check your inbox when the installer sends its test message.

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
| Backups | View available backup status; perform actual backup and restore on the server |

The screenshots below are from a synthetic demonstration instance. The example email addresses and organizations are fictional. Some images were captured on an earlier version of the console; follow the instructions for 0.1.20.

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

### Update to a new version

1. Read the release notes. Download and verify the new distribution archive and unpack it into a separate release directory.
2. From the **existing installed deploy directory**, create and verify a fresh encrypted backup as described above. Retain the original keys and the previous image.
3. With the backup environment variables set, run:

```sh
sh deploy.sh /path/to/unpacked-new-release
```

The deployment script verifies the release checksums, loads the new image, attempts a pre-deployment backup, records the previous image, runs migrations and starts Operanda services. Check its output and do not proceed if any backup or migration step fails. Make the independently verified backup in step 2 even when the script also takes one.

Do not run the first-install command again, delete volumes or overwrite `prod.env` and `secrets/` with fresh defaults. Keep the installed deployment scripts; check the release's instructions for any required deployment-kit changes.

After the update, verify the health endpoint, version in Admin → System, login, one mail delivery and a representative task workflow. Confirm that the background services are running.

### Roll back

If the earlier application image is compatible with the current database schema, the supplied script can return to the previously recorded image:

```sh
sh rollback.sh
```

Do not assume that an older image can read a database after a migration. If the database must also be restored, follow the recovery procedure using the backup and matching application version. An in-place restore replaces current data: changes made after the selected backup are lost. Verify the recovery plan and backup before changing the live installation.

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
| A new version fails | Inspect deployment and migration output. Roll back only if schema-compatible; otherwise recover from the verified backup. |

For normal operations, use the application and the supplied deployment tools. Do not edit task states, permission tables or encrypted identity records directly in PostgreSQL.
