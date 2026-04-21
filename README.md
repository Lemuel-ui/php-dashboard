# PHP Dashboard — Setup Guide

A beginner-friendly PHP + MySQL web app with user registration, login, logout, and a protected dashboard.

---

## 📁 Project Structure

```
php-dashboard/
├── index.php            ← Entry point (redirects automatically)
├── register.php         ← User registration form
├── login.php            ← User login form
├── logout.php           ← Destroys session and redirects
├── dashboard.php        ← Protected dashboard (login required)
├── setup.sql            ← Run this ONCE to create the database
├── assets/
│   └── css/
│       └── style.css    ← All styles
└── includes/
    ├── db.php           ← Database connection
    └── auth.php         ← Session helpers (isLoggedIn, requireLogin, etc.)
```

---

## ⚙️ Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- A local server like **XAMPP**, **WAMP**, **MAMP**, or **Laragon**

---

## 🚀 Quick Start (XAMPP example)

### Step 1 — Copy files
Place the `php-dashboard` folder inside your server's web root:
- XAMPP → `C:/xampp/htdocs/php-dashboard`
- MAMP  → `/Applications/MAMP/htdocs/php-dashboard`
- Linux → `/var/www/html/php-dashboard`

### Step 2 — Create the database
1. Start Apache and MySQL from your control panel.
2. Open **phpMyAdmin** → `http://localhost/phpmyadmin`
3. Click the **SQL** tab and paste the contents of `setup.sql`.
4. Click **Go**.

Alternatively, from the terminal:
```bash
mysql -u root -p < setup.sql
```

### Step 3 — Configure the database connection
Open `includes/db.php` and update these lines if needed:

```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');   // ← your MySQL username
define('DB_PASS', '');       // ← your MySQL password
define('DB_NAME', 'php_dashboard');
```

### Step 4 — Open in browser
Visit: `http://localhost/php-dashboard`

You'll be redirected to the login page. Click **Register here** to create an account!

---

## 🔒 Security Features

| Feature | How it's implemented |
|---|---|
| Password hashing | `password_hash()` with `PASSWORD_DEFAULT` (bcrypt) |
| Password verification | `password_verify()` |
| SQL injection prevention | Prepared statements (`$conn->prepare()`) |
| XSS prevention | `htmlspecialchars()` on all output |
| Session protection | `session_destroy()` on logout + cookie cleanup |
| Protected pages | `requireLogin()` helper redirects guests |

---

## 📄 How Each File Works

### `includes/db.php`
Creates a MySQLi database connection using the constants you define. Every page that needs the database includes this file.

### `includes/auth.php`
Starts the PHP session and provides three helper functions:
- `isLoggedIn()` — returns `true` if the user has an active session
- `requireLogin()` — redirects to login if the user is a guest
- `redirectIfLoggedIn()` — redirects logged-in users away from auth pages

### `register.php`
Validates the submitted form, checks for duplicate usernames/emails, hashes the password, and inserts the new user into the database.

### `login.php`
Looks up the username in the database and uses `password_verify()` to compare the submitted password against the stored hash. On success, stores the user ID, username, and email in the session.

### `dashboard.php`
Calls `requireLogin()` to block unauthenticated access, then queries the database for the logged-in user's details and displays them.

### `logout.php`
Clears the session array, deletes the session cookie, destroys the session, and redirects to the login page.
