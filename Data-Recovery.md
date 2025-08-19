# 🚑 Disaster Recovery (Backup & Restore)

This section covers **backups, restores, and server crashes**.

---

## 🔹 1. Backup Strategy

ERPNext data = **MariaDB database + site files**:

* **Database** → all records (customers, invoices, etc.)
* **Site files** → public & private file uploads, logs, configs

Recommended:

* Daily DB backup
* Weekly full site backup
* Offsite copy (S3, GDrive, rsync to another server)

---

## 🔹 2. Taking Backups

### Database only

```bash
cd ~/frappe-bench
bench --site erp.developbharat.com backup
```

* Stores backups in:

  ```
  sites/erp.developbharat.com/private/backups/
  ```

### Full site backup

```bash
bench --site erp.developbharat.com backup --with-files
```

---

## 🔹 3. Restore

### Restore database + files

```bash
cd ~/frappe-bench
bench --site erp.developbharat.com restore /path/to/backup.sql.gz --with-files
```

⚠️ Before restoring, ensure:

* Database is empty or dropped.
* Site exists in `sites/erp.developbharat.com`.

If restoring to a **new server**:

```bash
bench new-site erp.developbharat.com --mariadb-root-password YOURPASS --admin-password ADMINPASS
bench --site erp.developbharat.com restore /path/to/backup.sql.gz --with-files
```

---

## 🔹 4. Moving Sites to Another Server

1. On old server:

   ```bash
   tar -czf site-backup.tar.gz ~/frappe-bench/sites/erp.developbharat.com
   ```
2. Copy to new server:

   ```bash
   scp site-backup.tar.gz user@newserver:/home/user/frappe-bench/sites/
   ```
3. On new server:

   ```bash
   tar -xzf site-backup.tar.gz -C ~/frappe-bench/sites/
   bench --site erp.developbharat.com migrate
   ```

---

## 🔹 5. Full Server Rebuild (Crash Recovery)

If your production server dies:

1. Provision a new Ubuntu server.
2. Install dependencies (Python, Node.js, MariaDB, Redis).
3. Install bench:

   ```bash
   pipx install frappe-bench
   ```
4. Restore bench:

   ```bash
   bench init frappe-bench --frappe-branch version-15
   cd frappe-bench
   bench get-app erpnext --branch version-15
   ```
5. Restore site backup:

   ```bash
   cp -r /path/to/site ~/frappe-bench/sites/erp.developbharat.com
   bench --site erp.developbharat.com migrate
   ```
6. Reconfigure Supervisor + Caddy (reuse configs).
7. Start services:

   ```bash
   sudo supervisorctl start all
   ```

---

## 🔹 6. Offsite Backup Automation (Optional)

Add a cronjob (daily DB, weekly full site):

```bash
crontab -e
```

Example:

```
0 2 * * * cd /home/developbharat/frappe-bench && bench --site erp.developbharat.com backup
0 3 * * 0 cd /home/developbharat/frappe-bench && bench --site erp.developbharat.com backup --with-files
```

Sync to S3:

```bash
aws s3 sync ~/frappe-bench/sites/erp.developbharat.com/private/backups s3://mybucket/erpnext-backups/
```

---

## 🔹 7. Quick Disaster Scenarios

* **Accidental DB drop** → restore last `.sql.gz`
* **Server disk failure** → move site + DB backups to new server
* **Wrong migration/update** → rollback using last backup
* **Lost domain config** → site works locally, just re-point DNS & restart Caddy

