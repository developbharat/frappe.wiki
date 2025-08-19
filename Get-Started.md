# 🚀 ERPNext + Frappe Production Setup (Caddy + Supervisor)

This guide covers setup, app management, daily ops, and troubleshooting.

---

## 🔹 1. Bench Basics

### Create a new bench

```bash
bench init frappe-bench --frappe-branch version-15
cd frappe-bench
```

### Create a new site

```bash
bench new-site erp.developbharat.com
```

* Enter MariaDB root password & set Administrator password.

### Install ERPNext

```bash
bench get-app erpnext --branch version-15
bench --site erp.developbharat.com install-app erpnext
```

### Manage apps

```bash
# List installed apps
bench --site erp.developbharat.com list-apps

# Install another app
bench get-app hrms
bench --site erp.developbharat.com install-app hrms

# Uninstall
bench --site erp.developbharat.com uninstall-app hrms
```

---

## 🔹 2. Supervisor Setup

```bash
bench setup supervisor
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl restart all
sudo supervisorctl status
```

Expected services:

* redis-cache
* redis-queue
* gunicorn (frappe-web)
* node-socketio
* workers (short, long, scheduler)

---

## 🔹 3. Caddy Reverse Proxy

### Caddyfile (`/etc/caddy/Caddyfile`)

```caddyfile
erp.developbharat.com {
    encode gzip

    # Static assets
    @assets path /assets/*
    handle @assets {
        root * /home/developbharat/frappe-bench/sites
        file_server
        header Cache-Control "max-age=31536000"
    }

    # Uploaded files
    @files path /files/*
    handle @files {
        root * /home/developbharat/frappe-bench/sites
        file_server
    }

    # Protected files
    @protected path /protected/*
    handle @protected {
        root * /home/developbharat/frappe-bench/sites
        file_server
    }

    # Web requests → frappe (gunicorn)
    reverse_proxy localhost:8000

    # SocketIO
    handle_path /socket.io/* {
        reverse_proxy localhost:9000
    }
}
```

Reload:

```bash
sudo systemctl reload caddy
```

---

## 🔹 4. Daily Operations

```bash
# Restart everything
sudo supervisorctl restart all

# Update bench + apps
cd ~/frappe-bench
bench update
sudo supervisorctl restart all

# Apply schema changes
bench --site erp.developbharat.com migrate

# Clear caches
bench --site erp.developbharat.com clear-cache
bench --site erp.developbharat.com clear-website-cache
```

---

## 🔹 5. Logs

Bench logs:

```
~/frappe-bench/logs/
```

Examples:

```bash
tail -f logs/web.error.log
tail -f logs/worker.error.log
tail -f logs/socketio.error.log
```

Caddy logs:

```bash
journalctl -u caddy -f
```

Supervisor logs (if needed):

```bash
sudo supervisorctl tail frappe-bench-web:frappe-bench-frappe-web
```

---

## 🔹 6. Permissions

If bench is inside `/home/<user>`:

```bash
sudo chmod o+rx /home/<user>
```

Alternative (preferred):
Move it to `/srv/frappe-bench` or `/var/www/frappe-bench` so you don’t have to expose your home dir.

---

## 🔹 7. Multi-Site

```bash
# Create another site
bench new-site site2.example.com

# Install ERPNext
bench --site site2.example.com install-app erpnext

# Add in Caddyfile
site2.example.com {
    reverse_proxy localhost:8000
}
```

---

## 🔹 8. Troubleshooting (Playbook)

### 403 Forbidden (assets)

* Likely permissions.
* Check file perms:

  ```bash
  ls -l /home/<user>/frappe-bench/sites/assets/frappe/dist/js/...
  ```
* Fix by allowing traversal:

  ```bash
  sudo chmod o+rx /home/<user>
  ```

---

### 404 Not Found (assets)

* Usually root mismatch in Caddyfile.
* Assets must point to `/frappe-bench/sites`, not `/frappe-bench/sites/assets`.

---

### ERPNext not visible

* ERPNext not installed on site:

  ```bash
  bench --site erp.developbharat.com install-app erpnext
  ```

---

### Socket.IO errors (chat, realtime not working)

* Ensure node-socketio service is running:

  ```bash
  sudo supervisorctl status
  ```
* Ensure Caddy has:

  ```caddyfile
  handle_path /socket.io/* {
      reverse_proxy localhost:9000
  }
  ```

---

### Database errors (after update)

* Run migrations:

  ```bash
  bench --site erp.developbharat.com migrate
  sudo supervisorctl restart all
  ```

---

### “Too many redirects” (HTTPS loop)

* Check you don’t have both `https://` forced by Caddy **and** ERPNext.
* In `site_config.json`, remove `"ssl_certificate": ...` and `"ssl_certificate_key": ...` (Caddy manages SSL).

---

### Worker not processing jobs

* Restart workers:

  ```bash
  sudo supervisorctl restart frappe-bench-workers:*
  ```
* Check Redis is running:

  ```bash
  redis-cli ping
  ```

---

### Site won’t load at all

* Check which sites exist:

  ```bash
  ls ~/frappe-bench/sites
  ```
* Ensure your production domain matches a folder there.
* If you created `site1.local`, rename:

  ```bash
  mv ~/frappe-bench/sites/site1.local ~/frappe-bench/sites/erp.developbharat.com
  ```

---

✅ With this README you now have:

* **Setup** (bench, apps, sites)
* **Services** (Supervisor, Caddy)
* **Daily ops** (update, restart, migrate, cache)
* **Troubleshooting guide**
