# AtsanGas Distribution Management System (DMS)

<p align="center">
  <img src="public/img/atsan.jpeg" alt="Atsan Gas Logo" width="120">
</p>

<p align="center">
  <strong>A full-featured, multi-role Distribution Management System for Atsan Petrochemicals</strong><br>
  Built with Laravel · AdminLTE · MySQL
</p>

---

## 📋 Table of Contents

- [About the System](#about-the-system)
- [System Roles](#system-roles)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Production Deployment](#production-deployment)
- [How to Use the System](#how-to-use-the-system)
  - [Admin Panel](#admin-panel)
  - [Distributor Panel](#distributor-panel)
  - [Dealer Panel](#dealer-panel)
- [Default Credentials](#default-credentials)
- [Password Policy](#password-policy)
- [Session & Security](#session--security)
- [File Exports](#file-exports)

---

## About the System

**AtsanGas DMS** is a web-based Distribution Management System built for **Atsan Petrochemicals**. It manages the full distribution cycle of LPG cylinders from the head office (Admin) down to Distributors, Dealers, and end Consumers.

The system supports:
- Multi-level hierarchy: **Admin → Distributor → Dealer → Consumer**
- Booking and purchase management
- Consumer registration with ID proof and gas book tracking
- Product price management per distribution level
- Real-time dashboards with recent activity summaries
- Export to Excel and CSV
- Toast notification alerts for all actions

---

## System Roles

| Role | Access Level | Description |
|------|-------------|-------------|
| **Super Admin** | Full Access | Manages all distributors, dealers, consumers, products, bookings, purchases, and system settings |
| **Distributor** | Mid-Level | Manages assigned dealers and their consumers; views purchases and bookings within their network |
| **Dealer** | Operational | Manages their own consumers, creates bookings and views product prices |

---

## Features

### 🛡️ Admin
- Dashboard with stats: total distributors, dealers, consumers, bookings
- Manage **Distributors** (create, edit, delete, import via Excel)
- Manage **Dealers** (create, edit, delete, import via Excel)
- Manage **Consumers** (create, edit, delete, filter by dealer)
- Manage **Products** with separate pricing for distributors, dealers, and consumers
- Manage **Purchases** from distributors
- Manage **Bookings** across all levels
- Manage **States** and **Districts**
- Export consumer and booking data to **Excel / CSV**
- Toast notifications for all CRUD actions

### 🏭 Distributor
- Dashboard with recent bookings and product list
- View dealers under their network
- View consumers under their dealers
- View purchases and bookings
- Export consumer data to **Excel / CSV**

### 🏪 Dealer
- Dashboard with stats: consumers, bookings, recent orders
- Manage **Consumers** (create, edit, delete)
- Create and manage **Bookings** for consumers
- View **Product Prices** set by admin
- Export consumer data to **Excel / CSV**

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend Framework | Laravel 11 |
| Frontend | AdminLTE 3.2, Bootstrap 4 |
| Database | MySQL |
| Authentication | Laravel Sanctum / Session |
| Tables | DataTables 1.13.6 |
| Export | DataTables Buttons (Excel, CSV) |
| Icons | Font Awesome 5 |
| Notifications | AdminLTE Toasts |
| Timezone | Asia/Kolkata (IST) |

---

## Requirements

- PHP >= 8.2
- Composer >= 2.x
- Node.js >= 18.x & npm
- MySQL >= 8.0
- Laravel 11.x

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd AtsanGas-DMS
```

### 2. Install PHP Dependencies

```bash
composer install --optimize-autoloader --no-dev
```

### 3. Install Node Dependencies

```bash
npm install
npm run build
```

### 4. Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

Edit `.env` with your database credentials:

```env
APP_NAME="AtsanGas DMS"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://your-domain.com
APP_TIMEZONE=Asia/Kolkata

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=atsangas_dms
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

SESSION_DRIVER=database
SESSION_LIFETIME=30
SESSION_ENCRYPT=true
```

### 5. Run Migrations & Seeders

```bash
php artisan migrate --seed
```

### 6. Set Storage Permissions

```bash
php artisan storage:link
chmod -R 775 storage bootstrap/cache
```

### 7. Optimize for Production

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
```

---

## Production Deployment

> **Important:** Follow these steps carefully when deploying to a live server.

### Environment Settings

Ensure your `.env` has the following for production:

```env
APP_ENV=production
APP_DEBUG=false
LOG_LEVEL=error
SESSION_LIFETIME=30
SESSION_ENCRYPT=true
```

### Artisan Commands on Deploy

```bash
# Clear old caches first
php artisan cache:clear
php artisan config:clear
php artisan view:clear
php artisan route:clear

# Then cache everything
php artisan optimize
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Cron Job (for scheduled tasks)

Add to your server's crontab:

```bash
* * * * * cd /path-to-project && php artisan schedule:run >> /dev/null 2>&1
```

### Web Server

Configure your Nginx or Apache to point to the `/public` directory.

**Nginx example:**

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/atsangas-dms/public;

    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

---

## How to Use the System

### Admin Panel

**Login:** Navigate to `/login` and sign in with your admin credentials.

#### Managing Distributors
1. Go to **Distributors** in the sidebar
2. Click **Add Distributor** to create a new one
3. Fill in Name, Phone, Address details
4. Password is **auto-generated**: first 4 chars of name + first 4 digits of phone (e.g., `test1234`)
5. You can also import distributors via **Excel import**

#### Managing Dealers
1. Go to **Dealers** in the sidebar
2. Click **Add Dealer** to create — assign to a distributor
3. Password auto-generated the same way as distributors
4. Excel import also supported

#### Managing Consumers
1. Go to **Consumers** in the sidebar
2. Filter by dealer using the dropdown
3. Click **Edit** to update consumer details
4. Export the list using **Excel** or **CSV** buttons

#### Managing Products & Prices
1. Go to **Products** in the sidebar
2. Click **Add Product** — enter name, HSN code
3. Set three price tiers: **Distributor Price**, **Dealer Price**, **Consumer Price**
4. These prices cascade down to respective user dashboards

#### Managing Purchases
1. Go to **Purchases** in the sidebar
2. Record purchases from distributors
3. View and track purchase history

#### Managing Bookings
1. Go to **Bookings** in the sidebar
2. View all bookings from all dealers
3. Update booking status as needed

---

### Distributor Panel

**Login:** Navigate to `/login` with distributor credentials.

#### Dashboard
- See your dealers summary and recent bookings
- View products available in your network

#### Viewing Dealers
1. Go to **Dealers** in sidebar
2. View list of all dealers under your account

#### Viewing Consumers
1. Go to **Consumers** in sidebar
2. Filter by dealer to narrow down
3. Export to **Excel** or **CSV**

#### Viewing Purchases & Bookings
- View purchase history relevant to your network
- View all bookings from your dealers

---

### Dealer Panel

**Login:** Navigate to `/login` with dealer credentials.

#### Dashboard
- See consumer count, booking stats, recent activity

#### Managing Consumers
1. Go to **Consumers** in the sidebar
2. Click **Add Consumer** to register a new consumer
3. Fill in: Name, Phone, Address, ID Proof Type & Number, Connection Type, Cylinder Size, Gas Book Number, Security Deposit
4. Edit or delete consumers as needed
5. Export to **Excel** or **CSV**

#### Creating Bookings
1. Go to **Bookings** → **Create Booking**
2. Select consumer from your list
3. Select product — price pre-filled from admin settings
4. Submit the booking

#### Viewing Product Prices
1. Go to **Product Prices** in the sidebar
2. View all available products and their consumer-facing prices

---

## Default Credentials

> ⚠️ **Change these immediately after first login in production!**

| Role | Default Phone | Default Password |
|------|--------------|-----------------|
| Admin/Super Admin | Set during seeding | Set during seeding |
| Distributor | As created by admin | `[first4letters][first4digits]` |
| Dealer | As created by admin | `[first4letters][first4digits]` |

**Password Example:** A distributor named `"Rajan Kumar"` with phone `9876543210` gets password: `raja9876`

---

## Password Policy

Passwords are **auto-generated** in this format:
- First 4 characters of name (lowercase)
- First 4 digits of phone number

Example:
- Name: `Test Dealer`, Phone: `1234567890` → Password: `test1234`

Users should be asked to change their password after first login.

---

## Session & Security

| Setting | Value |
|---------|-------|
| Session Driver | Database |
| Session Lifetime | **30 minutes** (idle) |
| Session Encryption | **Enabled** |
| Timezone | **Asia/Kolkata (IST, UTC+5:30)** |
| CSRF Protection | Enabled on all forms |
| HTTP-Only Cookies | Enabled |

Sessions expire after **30 minutes of inactivity**. Users will be redirected to the login page automatically.

---

## File Exports

The system supports **Excel (.xlsx)** and **CSV** exports on:

| Page | Admin | Distributor | Dealer |
|------|-------|-------------|--------|
| Consumers | ✅ Excel, CSV | ✅ Excel, CSV | ✅ Excel, CSV |

Export buttons appear above the consumer data table. The first column (Actions) is excluded from exports.

---

## Directory Structure (Key Files)

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Admin/          # Admin controllers
│   │   ├── Distributor/    # Distributor controllers
│   │   └── Dealer/         # Dealer controllers
│   └── Requests/           # Form validation classes
├── Models/                 # Eloquent models
resources/
├── views/
│   ├── admin/              # Admin views
│   ├── distributor/        # Distributor views
│   ├── dealer/             # Dealer views
│   ├── layouts/            # Layout files (adminlte, distributor, dealer, guest)
│   └── partials/           # Shared partials (crud styles, etc.)
routes/
├── web.php                 # All web routes
database/
├── migrations/             # All DB migrations
└── seeders/                # DB seeders
```

---

## License

This project is proprietary and developed for **Atsan Petrochemicals**. All rights reserved.

---

<p align="center">Made with ❤️ for Atsan Petrochemicals · AtsanGas DMS v1.0</p>
