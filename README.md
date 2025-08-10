# WebHR – Mini HR Onboarding System

**Author:** Naveed Ahmed  
**Email:** naveed.sarohani@gmail.com  

A fully plain PHP-based **HR onboarding system** built with a modular **MVC architecture**.  
Implements **PSR-12 coding standards**, a **service layer**, and **single entry-point routing** for scalability, maintainability, and security.

---

## 📌 Features

- **Modular MVC Structure** – Separation of concerns for controllers, models, and views.
- **PSR-12 Compliant** – Industry-standard formatting and naming conventions.
- **Service Layer** – Business logic separated from controllers.
- **Single Entry-Point** – `.htaccess` routing with middleware for request interception and security.
- **OOP-based** – Fully object-oriented design for scalability and easy maintenance.
- **Caching with Redis** – Page-level caching and targeted invalidation for optimal performance.
- **Dropbox Integration** – Server-to-server file management with 2GB free storage.
- **SendGrid Emailing** – Transactional email support with single sender verification.
- **MongoDB Atlas** – Cloud database integration for specific data storage needs.
- **MySQL Support** – Core relational database storage.
- **Scalable Folder Structure** – Designed for large-scale projects and easy onboarding for new developers.

---

## 🚀 Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/naveedsarohani/mini-hr-onboarding.git
```

### 2️⃣ Install Dependencies
```bash
composer install
```

### 3️⃣ Database Migration
```bash
php database/migrate.php
```
This creates all required tables.

### 4️⃣ Seed Initial Data
```bash
php database/seed.php
```
Seeds admin account and department records.

### 5️⃣ Run Development Server
```bash
php -S localhost:8000 -t public
```
Application will be served from the `public/` directory.

---

## 🔧 3rd Party Integrations

### 📂 Dropbox
1. Create an app at [Dropbox Developers](https://www.dropbox.com/developers/apps).
2. Enable permissions:
   - `files.metadata.write`
   - `files.metadata.read`
   - `files.content.write`
   - `files.content.read`
   - `sharing.write`
   - `sharing.read`
3. Generate **Authorization Code**:
   ```
   https://www.dropbox.com/oauth2/authorize?client_id=YOUR_APP_ID&response_type=code&token_access_type=offline
   ```
4. Exchange for **Refresh Token** via:
   ```
   POST https://api.dropboxapi.com/oauth2/token
   ```
5. Store refresh token in `.env`.

---

### 📧 SendGrid
1. Create a free account at [SendGrid](https://sendgrid.com).
2. Generate an **API Key**.
3. Set up **Single Sender Verification**.

---

### 🗄 Redis Cloud
1. Create a free account at [Redis Cloud](https://cloud.redis.io/).
2. Create a **30MB free database**.
3. Retrieve connection credentials and store in `.env`.

---

### 🍃 MongoDB Atlas
1. Sign up at [MongoDB Cloud](https://cloud.mongodb.com/).
2. Create a cluster & whitelist IP `0.0.0.0/0` (for dev only).
3. Create a database user and note the **connection URL**.

---

## ⚠️ Notes
- **Caching Strategy**:  
  - Page-level caching with selective invalidation.
  - Frequently queried data (e.g., department lists) cached per-page.
  - Search results are **not** cached.
- **Hosting Limitations**:  
  - Many free hosting providers (e.g., InfinityFree) don’t support MongoDB or Redis.
  - Deployment to Docker-based services (like Render) requires paid plans.

