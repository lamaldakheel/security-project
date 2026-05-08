# Secure Web Application — Security Vulnerabilities Detection & Mitigation

A Flask-based user management system that demonstrates common web security vulnerabilities and their mitigations. The project contains **two separate applications** running side by side:

- `vulnerable_app.py` — contains intentional security flaws
- `secure_app.py` — contains the mitigated, secure version

This allows direct comparison of each vulnerability and its fix.

---

## Project Structure

```
security-project/
├── vulnerable_app.py       # App with intentional vulnerabilities
├── secure_app.py           # App with security mitigations applied
├── create-admin.py         # Script to create an admin user
├── style.css               # Shared stylesheet
├── requirements.txt        # Python dependencies
├── database_vulnerable.db  # Auto-created on first run
├── database_secure.db      # Auto-created on first run
└── templates/
    ├── login.html
    ├── register.html
    └── dashboard.html
```

---

## Installation

**1. Install dependencies**

```bash
pip install -r requirements.txt
pip install cryptography
```

---

## Running the Applications

 run **both apps at the same time** — open two separate terminals.

**Terminal 1 — Vulnerable app:**

```bash
python vulnerable_app.py
```

Open: http://127.0.0.1:5001

---

**Terminal 2 — Secure app:**

```bash
python secure_app.py
```

Open: https://127.0.0.1:5002

> The browser will show a security warning for the secure app because it uses a self-signed certificate. Click **Advanced** then **Proceed to localhost** to continue. This is expected OR just make it http.

---

## Setting Up an Admin Account

Before testing access control, create an admin user by running:

```bash
python create-admin.py
```

This inserts an admin account into the secure app's database with the following credentials:

```
Username: admin
Password: @admin1234
```

---

## How to Test the Security Features

Run both apps and test each vulnerability below. Compare the behavior between http://localhost:5001 (vulnerable) and https://localhost:5002 (secure).

---

### Test 1: SQL Injection

1. Go to the login page on **both apps**
2. Enter the following :

```
Username: ' OR '1'='1' --
Password: anything
```

| App | Expected Result |
|---|---|
| Vulnerable (port 5001) | Login succeeds — authentication bypassed |
| Secure (port 5002) | Login fails — invalid credentials |

---

### Test 2: Password Storage

1. Register a new user on both apps at `/register`
2. Run the following commands to inspect the stored passwords:

```bash
sqlite3 database_vulnerable.db "SELECT username, password FROM users;"
sqlite3 database_secure.db "SELECT username, password FROM users;"
```

| App | Expected Result |
|---|---|
| Vulnerable (port 5001) | Short MD5 hash — easy to crack |
| Secure (port 5002) | Long bcrypt hash starting with `$2b$` |

---

### Test 3: Cross-Site Scripting (XSS)

1. Log in on **both apps**
2. Go to the dashboard and type the following in the comment box:

```html
<script>alert('XSS Attack!')</script>
```

| App | Expected Result |
|---|---|
| Vulnerable (port 5001) | A popup appears — script executed in browser |
| Secure (port 5002) | Input shown as plain text — script does not execute |

---

### Test 4: Access Control

1. Log in as a **regular user** on both apps
2. Navigate directly to `/admin` in the browser:

```
http://localhost:5001/admin
https://localhost:5002/admin
```

| App | Expected Result |
|---|---|
| Vulnerable (port 5001) | Admin page loads with no restriction |
| Secure (port 5002) | 403 Forbidden — access denied |

3. On the secure app, log in as admin and visit `/admin` again — access is granted only to the admin account.

---

### Test 5: Encryption & Session Security

**Secret key — inspect the source code:**

```python
# vulnerable_app.py
app.secret_key = "abc123"          # Weak, hardcoded, guessable

# secure_app.py
app.secret_key = os.urandom(32)    # Random 256-bit key generated at startup
```

**HTTPS vs HTTP — check the browser address bar:**

| App | Expected Result |
|---|---|
| Vulnerable (port 5001) | Runs on `http://` — no padlock, traffic unencrypted |
| Secure (port 5002) | Runs on `https://` — padlock visible, traffic encrypted with TLS |

---

## Security Mitigations Summary

| # | Vulnerability | Vulnerable App | Secure App |
|---|---|---|---|
| 1 | SQL Injection | Raw f-string query | Parameterized `?` query |
| 2 | Password Storage | MD5 (no salt) | bcrypt (with random salt) |
| 3 | XSS | Raw input + `\|safe` filter | `bleach.clean()` + Jinja2 escaping |
| 4 | Access Control | No role check | Role-based access control (RBAC) |
| 5 | Encryption | Plain HTTP, weak secret key | HTTPS (TLS), random 256-bit key |

---

