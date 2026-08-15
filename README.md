# Business Directory Platform

A multi-role local business listing and directory platform built with Laravel. Businesses can be listed under categories and subcategories, browsed by location, and reviewed by customers — similar in concept to Yelp or Yellow Pages.

## Features

- **Multi-role access control** — Admin, Business Owner, and Customer roles, each with dedicated middleware and dashboards
- **Business listings** — create, edit, and browse listings with images, services, contact details, and location data
- **Category & subcategory browsing** — hierarchical classification for organizing listings
- **Location-based search** — cascading Country → State → City dropdowns to narrow down listings by location
- **IP-based geolocation** — automatically detects the visitor's country on the homepage to personalize results
- **Customer reviews & ratings** — customers can leave reviews on listings, with average rating calculated per listing
- **Social authentication** — login via Google or Facebook (Laravel Socialite), in addition to standard email/password
- **Email verification & password reset** — full authentication flow including verified email requirements and custom reset notifications
- **Admin panel** — manage categories, subcategories, listings, business owners, and customers from a dedicated `/manage` dashboard
- **Data tables** — server-side searchable/sortable tables for admin listing management (Yajra DataTables)

## Tech Stack

- **Backend:** PHP 8.2+, Laravel 11
- **Frontend:** Blade, Tailwind CSS, Alpine.js, Vite
- **Auth:** Laravel Breeze/Fortify-style auth scaffolding + Laravel Socialite (Google, Facebook)
- **Database:** MySQL (Eloquent ORM)
- **Other packages:**
  - `stevebauman/location` — IP-based geolocation
  - `yajra/laravel-datatables-oracle` — server-side admin data tables
  - `twilio/sdk` — SMS/notification capability (integration point available)

## Data Model

| Model | Description |
|---|---|
| `User` | Supports Admin, Owner, and Customer roles; includes social login fields (`google_id`, `facebook_id`) |
| `Listing` | Core business entity — name, description, category/subcategory, location, contact info, gallery images, status |
| `Category` / `SubCategory` | Hierarchical classification for listings |
| `Review` | Customer reviews and ratings tied to a listing |
| `Country` / `State` / `City` | Location reference data used for cascading dropdowns and search |

## Roles & Access

| Role | Access |
|---|---|
| **Admin** | Full control — manage categories, subcategories, all listings, owners, and customers via `/manage` |
| **Owner** | Manage their own business listing(s) |
| **Customer** | Browse listings, leave reviews and ratings, manage their own profile |

Access is enforced via dedicated middleware (`AdminMiddleware`, `OwnerMiddleware`, `CustomerMiddleware`, and a combined `AdminOrOwnerMiddleware`).

## Getting Started

### Prerequisites
- PHP >= 8.2
- Composer
- Node.js & npm
- MySQL

### Installation

```bash
# Clone the repository
git clone https://github.com/Nowsher-Nahid/Laravel-businessApp.git
cd Laravel-businessApp

# Install PHP dependencies
composer install

# Install JS dependencies
npm install

# Copy environment file and generate app key
cp .env.example .env
php artisan key:generate

# Configure your database credentials in .env, then run migrations
php artisan migrate

# (Optional) seed sample data
php artisan db:seed

# Build frontend assets
npm run build
# or for local development with hot reload:
npm run dev

# Serve the application
php artisan serve
```

### Environment Configuration

Update the following in your `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=business_app
DB_USERNAME=root
DB_PASSWORD=

# Social login (optional)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URL=

FACEBOOK_CLIENT_ID=
FACEBOOK_CLIENT_SECRET=
FACEBOOK_REDIRECT_URL=

# SMS (optional)
TWILIO_SID=
TWILIO_AUTH_TOKEN=
TWILIO_FROM=
```

## Project Structure

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/              # Authentication (login, register, verify, reset, Socialite)
│   │   ├── BusinessController.php
│   │   ├── BusinessOwnerController.php
│   │   ├── CategoryController.php
│   │   ├── CustomerController.php
│   │   ├── DashboardController.php
│   │   ├── HomeController.php
│   │   ├── ListingController.php
│   │   └── SubCategoryController.php
│   └── Middleware/             # Role-based access control
├── Models/
│   ├── User.php
│   ├── Listing.php
│   ├── Category.php
│   ├── SubCategory.php
│   ├── Review.php
│   ├── Country.php / State.php / City.php
resources/
├── views/                      # Blade templates (public site + admin panel)
routes/
└── web.php                     # All public, auth, and admin routes
```

## Roadmap / Known Gaps

- Admin "add/edit owner" and "add/edit customer" flows are scaffolded in routes but not yet fully implemented
- Twilio SMS integration is included as a dependency but not yet wired into any controller — available as an integration point for future notification features

## License

This project is open-sourced software.
