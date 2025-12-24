# Hotel Management System

A production-ready Hotel Management System built with PHP (MVC), MySQL, and TailwindCSS.

## Features

- **Dashboard**: Real-time overview of rooms, bookings, and revenue.
- **Room Management**: Add, edit, delete rooms and manage statuses (Available, Booked, Cleaning, Maintenance).
- **Guest Management**: Maintain guest profiles with contact details and history.
- **Booking System**: Create reservations, calculate costs, and track statuses.
- **Payments**: Record payments (Cash, Card, Mobile Money) and generate revenue reports.
- **Reports**: View daily/monthly booking reports and revenue analysis.
- **Role-based Access**: Admin and Receptionist roles. Admin can manage staff users.

## Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache Web Server (with mod_rewrite enabled)
- Node.js & NPM (for TailwindCSS build)

## Installation

1.  **Clone the repository** (or extract the files) to your web root (e.g., `C:\xampp\htdocs\hotel`).

2.  **Database Setup**:

    - Create a database named `hotel_db`.
    - Import the `sql/schema.sql` file into your database.
    - Default credentials:
      - Admin: `admin@hotel.com` / `password`
      - Staff: `staff@hotel.com` / `password`

3.  **Configuration**:

    - Open `config/config.php` and update database credentials if necessary.
    - Update `base_url` if your project path is different.

4.  **Install Dependencies & Build Assets**:

    ```sh
    npm install
    npm run build
    ```

5.  **Run the Application**:
    - Access the application in your browser: `http://localhost/hotel/public/`

## Project Structure

- `app/`
  - `controllers/`: Application logic (e.g., Auth, Bookings, Rooms).
  - `models/`: Database interaction classes.
  - `views/`: HTML templates / UI.
- `core/`: Framework base classes (Router, Database, Model).
- `public/`: Entry point (`index.php`), CSS, JS, and uploads.
- `sql/`: Database schema scripts.
- `config/`: Configuration files.

## Security Features used

- **PDO Prepared Statements**: Prevents SQL Injection.
- **Password Hashing**: Uses `password_hash()` (Bcrypt).
- **Session Management**: Secure login/logout flows.
- **Input Sanitization**: Basic HTML escaping in views.

## License

MIT
