MongoDB → Azure Blob Backups (Prod & Dev)

Purpose
Automated daily backups for both Production and Development MongoDB databases, stored in Azure Blob Storage with 30-day automatic retention.

Output format: compressed .gz mongodump archives
Runs on: the MongoDB VM(s) via cron + shell scripts

Quick summary

Two scripts live on the DB VM(s):

mongo_backup_prod_only.sh — backs up Production

mongo_backup_dev_now.sh — backs up Development

Upload target: Azure Storage → <STORAGE_ACCOUNT> → container <CONTAINER_NAME> (e.g., mongodb-backups)

Paths & naming:

.../<REGION>/prod/<PROJECT>_prod_<YYYY-MM-DD>.gz

.../<REGION>/dev/<PROJECT>_dev_<YYYY-MM-DD>.gz

Retention: 30 days, enforced by Azure Lifecycle Management (no delete in scripts)

Tools used: mongodump (MongoDB), azcopy (Azure upload), Lifecycle Management

Architecture (high level)
flowchart TB
  subgraph DEV["Dev DB VM"]
    D1[(MongoDB :27017)]
    S1[/mongo_backup_dev_now.sh/]
    C1[cron (daily)]
  end

  subgraph PROD["Prod DB VM"]
    D2[(MongoDB :27017)]
    S2[/mongo_backup_prod_only.sh/]
    C2[cron (daily)]
  end

  A[(Azure Blob Storage\n<STORAGE_ACCOUNT> / <CONTAINER_NAME>)]
  R[Lifecycle rule:\nDelete blobs > 30 days]

  C1 --> S1 -->|mongodump| D1
  S1 -->|AzCopy| A
  C2 --> S2 -->|mongodump| D2
  S2 -->|AzCopy| A
  A --> R

What the scripts do
1) mongo_backup_prod_only.sh (Production)

Resolves the MongoDB host as <PROD_HOSTNAME> (matches the server TLS cert)

Runs mongodump to a local compressed archive, then uploads to Azure

Example (sanitized) command inside the script:

mongodump \
  --uri="mongodb://<MONGO_USER>:<MONGO_PASS>@<PROD_HOSTNAME>:27017/<DB_NAME>?authSource=<AUTH_DB>&ssl=true" \
  --ssl \
  --sslCAFile="<CA_CERT_PATH>" \
  --sslAllowInvalidHostnames \
  --archive="/tmp/<PROJECT>_prod_$(date +%F).gz" \
  --gzip


Upload destination pattern:

https://<STORAGE_ACCOUNT>.blob.core.windows.net/<CONTAINER_NAME>/<REGION>/prod/<PROJECT>_prod_<YYYY-MM-DD>.gz?<SAS_QUERY>

2) mongo_backup_dev_now.sh (Development)

Same flow as prod, but targets <DEV_HOSTNAME> and uploads under /dev/:

Example (sanitized) command inside the script:

mongodump \
  --uri="mongodb://<MONGO_USER>:<MONGO_PASS>@<DEV_HOSTNAME>:27017/<DB_NAME>?authSource=<AUTH_DB>&ssl=true" \
  --tlsInsecure \
  --archive="/tmp/<PROJECT>_dev_$(date +%F).gz" \
  --gzip


Upload destination pattern:

https://<STORAGE_ACCOUNT>.blob.core.windows.net/<CONTAINER_NAME>/<REGION>/dev/<PROJECT>_dev_<YYYY-MM-DD>.gz?<SAS_QUERY>


Note: --sslAllowInvalidHostnames / --tlsInsecure can be removed if your TLS/SAN are correct.

One-time prerequisites (on the VM)

Mongo tools

mongodump --version


AzCopy

azcopy --version
# If missing:
# curl -sSL -o azcopy.tgz https://aka.ms/downloadazcopy-v10-linux
# tar -xzf azcopy.tgz && sudo install azcopy_linux_amd64*/azcopy /usr/bin/azcopy


CA certificate (if using TLS)

ls -l <CA_CERT_PATH>  # e.g., /opt/company/certs/mongodb-ca.crt


Hostnames
Ensure <PROD_HOSTNAME> / <DEV_HOSTNAME> resolve on the VM (via DNS or /etc/hosts).

Configuration (placeholders)

Update the scripts with your values:

Variable / Value	Example / Notes
<MONGO_USER> / <MONGO_PASS>	App DB user with dump permissions
<DB_NAME> / <AUTH_DB>	e.g., yourdb / yourdb
<PROD_HOSTNAME> / <DEV_HOSTNAME>	FQDNs or local IPs
<CA_CERT_PATH>	e.g., /opt/company/certs/mongodb-ca.crt
<STORAGE_ACCOUNT>	Azure Storage account name
<CONTAINER_NAME>	e.g., mongodb-backups
<REGION>	e.g., eastus
<PROJECT>	e.g., yourproject
<SAS_QUERY>	Container/account SAS query string (sv=...&srt=co&sp=lcw...)

SAS minimum permissions (upload-only):

Service: Blob

Resource types: container + object (srt=co)

Permissions: list + create + write (sp=lcw)

Protocol: HTTPS

Expiry: long enough; rotate before expiry

Store real credentials only on the VM (env files), never in Git.

Run a manual test

Production

bash ~/mongo_backup_prod_only.sh
# Expected log lines:
# "Checking SAS access…"
# "Dumping PROD locally -> /tmp/<PROJECT>_prod_<YYYY-MM-DD>.gz"
# "Uploading -> .../<REGION>/prod/<PROJECT>_prod_<YYYY-MM-DD>.gz?...”
# "✅ PROD backup uploaded for <YYYY-MM-DD>"


Development

bash ~/mongo_backup_dev_now.sh
# Similar output with .../dev/...


If SAS errors, generate a fresh SAS and update the script.
If connectivity times out, confirm <HOSTNAME>:27017 is reachable from this VM (NSG/VNet/DNS).

Daily scheduling (cron)

Open crontab:

crontab -e


Add entries (times are UTC, adjust to your needs):

# m  h  dom mon dow   command
# PROD daily @ 02:05 UTC
5  2  *   *   *   /home/<USER>/mongo_backup_prod_only.sh >> /home/<USER>/prod_backup.log 2>&1

# DEV daily @ 02:20 UTC
20 2  *   *   *   /home/<USER>/mongo_backup_dev_now.sh   >> /home/<USER>/dev_backup.log  2>&1


Check cron service (Ubuntu/Debian):

sudo systemctl status cron


Tail logs:

tail -n 100 /home/<USER>/prod_backup.log
tail -n 100 /home/<USER>/dev_backup.log

30-day retention (Azure Lifecycle)

We do not delete in the scripts.
Configure Lifecycle Management in Azure Storage to delete blobs older than 30 days under your container/prefix.

Portal path (generic):
Storage account → Data management → Lifecycle management → Add rule

Scope: Blob

Filter prefix: <CONTAINER_NAME>/ (or leave empty + filter by blob index tags/prefixes)

Action: Delete base blobs after 30 days since last modification

Troubleshooting
Symptom	Cause	Fix
ERROR: SAS invalid/expired	Wrong or expired SAS; wrong scope	Generate a new container/account SAS with srt=co, sp=lcw, HTTPS; update the script and retry.
TLS hostname mismatch	Cert CN/SAN doesn’t match host	Use proper FQDN that matches the cert, or use --sslAllowInvalidHostnames (only if you understand the risk).
Dev DB unreachable	NSG/VNet/firewall	Open 27017 appropriately, or run the dev script on the dev DB VM.
azcopy not found	Tool missing	Install AzCopy v10+ (see prerequisites).
Slow upload	Bandwidth/latency	Consider running backups on the same VNet/region as storage; retry with off-hours schedule.
Security notes

Keep SAS and DB credentials off Git; store only on the VM (e.g., root-owned env files with chmod 600).

Use least privilege SAS (list/create/write; no delete).

Rotate SAS/credentials periodically and immediately after any suspected leak.

Prefer TLS for prod; validate your CA and hostnames.

Image placeholders (optional)

Upload your screenshots to the repo (e.g., docs/images/) and embed like:

![Container view](docs/images/container-view.png)
![Cron sample](docs/images/cron-sample.png)
![Run output](docs/images/run-output.png)

Change log

YYYY-MM-DD — Initial version (generic, sanitized)

YYYY-MM-DD — Updated schedules / paths / SAS guidance

Appendix: Example env file (not in Git)
# /root/.mongo_backup_prod.env (example)
MONGO_USER=appUser
MONGO_PASS=CHANGE_ME


Your scripts should source an env file (root-only) rather than hardcoding credentials.
