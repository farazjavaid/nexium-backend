# Nexium Backend API

Laravel backend API for Nexium project with authentication, content management, and profile management.

## Requirements

- PHP >= 8.1
- Composer
- MySQL >= 8.0
- Node.js & NPM (for asset compilation if needed)

## Installation

### 1. Install Dependencies
```bash
composer install
```

### 2. Environment Configuration
```bash
cp .env.example .env
php artisan key:generate
```

Update `.env` with your database credentials:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nexium_db
DB_USERNAME=your_username
DB_PASSWORD=your_password

APP_URL=http://localhost:8000
```

### 3. Database Setup
```bash
# Create database
mysql -u root -p -e "CREATE DATABASE nexium_db"

# Run migrations
php artisan migrate
```

### 4. Storage Setup
```bash
php artisan storage:link
```

## Seeding Initial Data

### Run All Seeders (Recommended for First Setup)
```bash
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\AdminUserSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ServiceSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ClientSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ProjectSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\TestimonialSeeder
```

### Or Run Individually
```bash
# Admin User (email: admin@nexiumtrio.com, password: password)
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\AdminUserSeeder

# Services
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ServiceSeeder

# Clients
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ClientSeeder

# Projects
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ProjectSeeder

# Testimonials
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\TestimonialSeeder
```

## Running the Application

### Development Server
```bash
php artisan serve
```
API will be available at `http://localhost:8000`

### Production
```bash
# Optimize configuration
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Set proper permissions
chmod -R 775 storage bootstrap/cache
```

## Default Admin Credentials

After running AdminUserSeeder:
- **Email**: admin@nexiumtrio.com
- **Password**: password

## API Endpoints

### Public Routes
- `POST /api/login` - User authentication
- `POST /api/contacts` - Submit contact form
- `GET /api/services` - Get all services
- `GET /api/projects` - Get all projects
- `GET /api/clients` - Get all clients
- `GET /api/testimonials` - Get all testimonials

### Protected Routes (Require Authentication)
- `POST /api/logout` - Logout user
- `GET /api/user` - Get authenticated user
- `GET /api/profile` - Get user profile
- `PUT /api/profile` - Update profile
- `PUT /api/profile/password` - Change password
- `POST /api/profile/picture` - Upload profile picture
- `DELETE /api/profile/picture` - Delete profile picture
- CRUD operations for services, projects, clients, testimonials, contacts

## CORS Configuration

Update `config/cors.php` for frontend URLs:
```php
'allowed_origins' => [
    'http://localhost:3000',
    'https://your-frontend-domain.com',
],
```

## File Storage

Uploaded files are stored in `storage/app/public/`:
- Profile pictures: `storage/app/public/profile_pictures/`
- Service icons: `storage/app/public/service_icons/`
- Client logos: `storage/app/public/client_logos/`
- Project images: `storage/app/public/project_images/`

## Deployment Notes

### Environment Variables
Ensure these are set in production:
```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://your-api-domain.com
```

### Database Migration on Server
```bash
php artisan migrate --force
```

### Run Seeders on Production
```bash
# Run seeders to populate initial data
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\AdminUserSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ServiceSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ClientSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\ProjectSeeder
php artisan db:seed --class=Database\\Seeders\\initial_data_seeders\\TestimonialSeeder
```

### Clear Cache
```bash
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

## Tech Stack

- Laravel 11.x
- Laravel Sanctum (API Authentication)
- MySQL Database
- RESTful API Architecture
