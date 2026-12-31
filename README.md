# Daily Expense Management System

A web application built with **Laravel** to record, manage, and track daily expenses in one place. It helps users keep a clear record of where their money goes, organize spending by category, and review expense history whenever needed.

## Features

- User authentication (register, login, logout)
- Add, edit, and delete daily expenses
- Expense categories (e.g. Food, Transport, Bills, Shopping, Health, Other)
- Dashboard with total expenses overview
- View expense history with date-wise records
- Search and filter expenses by category or date
- Monthly expense summary and reports
- Clean, responsive interface built with Tailwind CSS

## Tech Stack

- **Backend:** Laravel (PHP)
- **Frontend:** Blade, Tailwind CSS, Vite
- **Database:** MySQL

## Installation

Clone the repository:

```bash
git clone https://github.com/zulqarnain-03/Daliy-expense-management-system.git
cd Daliy-expense-management-system
```

Install dependencies:

```bash
composer install
npm install
```

Set up the environment file:

```bash
cp .env.example .env
php artisan key:generate
```

Configure your database credentials in the `.env` file, then run migrations:

```bash
php artisan migrate
```

Build frontend assets and start the development server:

```bash
npm run build
php artisan serve
```

Open `http://127.0.0.1:8000` in your browser.

## Usage

1. Register an account and log in.
2. Add your daily expenses with amount, category, date, and a short note.
3. Use the dashboard to see your total spending.
4. Filter records by category or date to review where your money went.

## Author

**Zulqurnain Abbasi** — WordPress & Laravel Developer

- GitHub: https://github.com/zulqarnain-03

## License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).
