# Digital Garden

A minimalist web app for organizing ideas through themes and notes: each user gets a private "digital garden" where thoughts are organized into **Themes** (categories) and **Notes** (content blocks). Built with procedural PHP 8, MySQL (MySQLi), Tailwind CSS, and vanilla JavaScript.

> **Project status: work in progress.** Registration, login, session handling, and the landing/dashboard pages are implemented, and the full database schema is provided. The dashboard links to notes/themes/profile pages (`notes.php`, `themes.php`, `create.php`, `profile.php`) that are not in the repository yet, so theme/note CRUD screens are still to come. An object-oriented refactor is documented in [digital-garden-php-oop](https://github.com/Abd0id/digital-garden-php-oop).

## What's implemented

- Landing page (`digital-garden/index.php`)
- User registration (`digital-garden/register.php`) with server-side validation, password hashing, and MySQLi prepared statements
- Login (`digital-garden/log-in.php`, plus an earlier `login.php`/`auth.php` variant) with `password_verify` and session management
- Session-protected dashboard (`digital-garden/dashboard.php`) greeting the logged-in user
- Shared header/footer includes and Tailwind-styled responsive layout
- Database schema (`sql/schema.sql`) and class/use-case diagrams (`diagrams/`)

## Data model (`sql/schema.sql`)

- `users` — `id`, unique `username`, unique `email`, `inscription_date`, `password_hash`
- `themes` — `id`, `user_id` (FK, cascade delete), `name`, `color`, `created_at`
- `notes` — `id`, `theme_id` (FK, cascade delete), `title`, `content`, `importance` (1–5), `created_at`
- `tags` and `theme_tags` — many-to-many tagging for themes

## Tech stack

- PHP 8 (procedural), MySQL / SQL, MySQLi with prepared statements
- Tailwind CSS 4 (`@tailwindcss/cli` in `package.json`; compiled CSS in `src/output.css`)
- HTML5 and vanilla JavaScript (`public/index.js`)

## Project structure

```
config/database.php        # MySQLi connection (env-driven, see below)
digital-garden/
  index.php                # Landing page
  register.php             # Registration
  log-in.php               # Login
  login.php, auth.php      # Earlier login/auth variant
  dashboard.php            # Session-protected dashboard
includes/header.php, footer.php
sql/schema.sql             # Database + table creation
src/                       # Tailwind input/output and custom CSS
public/index.js            # Front-end script
diagrams/                  # Class and use-case diagrams
```

## Getting started

Requirements: PHP 8 with the MySQLi extension, a MySQL server, and Node.js/npm if you want to rebuild the CSS.

1. Clone the repository:
   ```bash
   git clone https://github.com/Abd0id/digital-garden.git
   cd digital-garden
   ```
2. Create the database and tables:
   ```bash
   mysql -u your_username -p < sql/schema.sql
   ```
   This creates the `digital_garden` database with the tables above.
3. Configure the connection. `config/database.php` reads these environment variables (set them in your server environment; do not commit real credentials):
   - `DB_HOST`
   - `DB_USER`
   - `DB_PASS`
   - `DB_NAME`
4. Serve the project root with your web server (e.g. XAMPP/Apache) or PHP's built-in server, then open the landing page at `digital-garden/index.php`:
   ```bash
   php -S localhost:8000
   # http://localhost:8000/digital-garden/index.php
   ```
5. (Optional) Rebuild Tailwind CSS after editing `src/input.css`:
   ```bash
   npm install
   npx @tailwindcss/cli -i src/input.css -o src/output.css
   ```

## Roadmap

- Notes and themes CRUD pages linked from the dashboard
- Profile/account settings page
- Consolidate the duplicate login/auth files
