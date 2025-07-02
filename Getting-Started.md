# Getting Started

Welcome to the PW-Panel (Perfect World User Panel) project! This guide will help you set up the panel on your local environment or server.

## Prerequisites

Before you begin, make sure you have the following installed:

- **PHP** (version 7.4 or higher recommended)
- **Composer** (PHP dependency manager)
- **Web Server** (Apache, Nginx, etc.)
- **MySQL** or compatible database
- **Git** (optional, for cloning the repository)

## Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/hrace009/PW-Panel.git
   cd PW-Panel
   ```

2. **Install Dependencies**
   ```bash
   composer install
   ```

3. **Configure Environment Variables**

   - Copy the example environment file and update it with your settings:
     ```bash
     cp .env.example .env
     ```
   - Edit the `.env` file to set your database credentials and other configuration.

4. **Generate Application Key**
   ```bash
   php artisan key:generate
   ```

5. **Run Migrations**
   ```bash
   php artisan migrate
   ```
   ```bash
   php artisan db:seed --class=ServiceSeeder
   ```

6. **Set Permissions**
   - Make sure the storage and cache directories are writable:
     ```bash
     chmod -R 775 storage bootstrap/cache
     ```

7. **Start the Development Server**
   ```bash
   php artisan serve
   ```
   - The application will be available at `http://localhost:8000/`.

## Usage

- Visit your configured URL in your browser.
- Register a new user or log in with existing credentials.
- Access the user panel features as required.

## Troubleshooting

- If you encounter any issues, check the log files in `storage/logs`.
- Ensure all prerequisites are installed and compatible versions are used.
- For database errors, double-check your `.env` configuration.

## Contributing

Feel free to fork the repository and submit pull requests. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the [MIT License](../LICENSE).