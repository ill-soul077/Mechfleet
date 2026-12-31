# Mechfleet

A web app for running an auto-repair shop: customers, vehicles, mechanics, work orders, parts and income. It is written in plain PHP with PDO and MySQL 8, without a framework, to show the SQL behind each feature.

## Features

- **Records:** pages for customers, vehicles, mechanics, services and products
- **Work orders:** create a job, assign a mechanic, add parts and prepare the invoice total
- **Safe stock updates:** adding a part locks the product row, checks the stock, saves the price at that moment and updates the totals in one transaction. Any error rolls everything back.
- **Reports:** totals, joins and set operations across the shop's data
- **SQL demo pages:** run example queries, compare query plans before and after an index, and watch a commit and a rollback

## Tech Stack

PHP, PDO, MySQL 8, HTML, CSS, JavaScript

## Run It

These steps use XAMPP on Windows. Any web server with PHP and MySQL 8 works too. The project was written for MySQL 8, so XAMPP's bundled MariaDB may behave differently.

1. Clone the project into the web folder:

   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/ill-soul077/Mechfleet.git
   ```

2. Start Apache and MySQL.
3. Create the database and load the sample data, from the project folder:

   Windows:

   ```bash
   scripts\refresh_db.bat
   ```

   Linux or macOS:

   ```bash
   bash scripts/refresh_db.sh
   ```

   The scripts need the `mysql` command on your PATH and use the MySQL user `root` with no password. To use other details, set `MYSQL_ARGS` first. You can also import `sql/ddl.sql` and then `sql/dml_seed.sql` in phpMyAdmin.

   > This resets the `mechfleet` database, so do not run it on data you want to keep.

4. If your MySQL details differ, edit `includes/config.php`.
5. Open <http://localhost/Mechfleet/public/> and log in with a sample manager, such as `robert.johnson@mechfleet.com`.

> **For local use only.** The login is a demo: with `DEV_MODE` on, it checks only that the manager's email exists. Do not put the app online without adding real passwords.

## Database

Nine tables and one view, with foreign keys, unique and check constraints, and indexes:

| Table | Holds |
|---|---|
| `manager`, `mechanics` | Staff |
| `customer`, `vehicle` | Customers and their vehicles |
| `service_details`, `product_details` | Services and parts in stock |
| `working_details`, `work_parts` | Work orders and the parts used |
| `income` | Payments |
| `vw_open_jobs` (view) | Jobs still open |

## Where to Find the SQL

| Topic | File |
|---|---|
| Schema and sample data | `sql/ddl.sql`, `sql/dml_seed.sql` |
| Transactions and row locking | `includes/business.php`, `public/sql_transactions_demo.php` |
| Joins and grouping | `public/reports.php`, `sql/queries/queries_joins.sql` |
| Subqueries and set operations | `public/setops_subqueries.php` |
| Window functions | `sql/queries/queries_window.sql` |
| Query plans and indexes | `public/sql_explain_demo.php` |

## Project Structure

```text
includes/      database connection, login, business rules, helpers
public/        pages, styles and scripts
public/api/    endpoint for adding parts
public/tests/  manual check pages for development
sql/           schema, sample data and example queries
scripts/       database reset scripts
```

## Author

Hassan Mohammed Naquibul Hoque ([@ill-soul077](https://github.com/ill-soul077))
