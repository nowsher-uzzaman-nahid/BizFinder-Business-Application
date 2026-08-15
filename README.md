# BizFinder

A Laravel local business directory platform. Businesses list themselves under categories, customers browse by location and leave reviews, and admins manage the whole platform.

## Features

- **Business listings** — create/browse listings with images, services, contact info, and location
- **Category & subcategory browsing** — hierarchical classification for listings
- **Location-based search** — cascading Country → State → City dropdowns
- **IP-based geolocation** — auto-detects visitor's country to personalize the homepage
- **Reviews & ratings** — customers rate listings; average rating calculated per listing
- **Social login** — Google & Facebook (Laravel Socialite), plus standard email/password
- **Email verification & password reset** — full auth flow with a custom reset template
- **Admin panel** — manage categories, subcategories, listings, owners, and customers from `/manage`
- **Data tables** — searchable/sortable admin tables (Yajra DataTables)

## Tech Stack

**Backend:** PHP 8.2+, Laravel 11
**Frontend:** Blade, Bootstrap CSS
**Auth:** Laravel auth scaffolding + Socialite (Google, Facebook)
**Database:** MySQL (Eloquent)
**Packages:** `stevebauman/location`, `yajra/laravel-datatables-oracle`, `twilio/sdk`

## Data Model

| Model | Purpose |
|---|---|
| `User` | Credentials, role (admin/owner/customer), social login IDs |
| `Listing` | The business — details, category/subcategory, location, images, status |
| `Category` / `SubCategory` | Hierarchical listing classification |
| `Review` | Customer rating + comment tied to a listing |
| `Country` / `State` / `City` | Location reference data for search |

## Roles

| Role | Can do |
|---|---|
| **Admin** | Full control — categories, subcategories, all listings, owners, customers |
| **Owner** | Manage their own business listing(s) |
| **Customer** | Browse listings, leave reviews, manage own profile |

Enforced via `AdminMiddleware`, `OwnerMiddleware`, `CustomerMiddleware`, and `AdminOrOwnerMiddleware`.

## Getting Started

**Requires:** PHP 8.2+, Composer, Node.js/npm, MySQL

```bash
git clone https://github.com/Nowsher-Nahid/Laravel-businessApp.git
cd Laravel-businessApp

composer install
npm install

cp .env.example .env
php artisan key:generate

# set your DB credentials in .env, then:
php artisan migrate
php artisan db:seed   # optional

npm run build         # or `npm run dev` for local hot reload
php artisan serve
```

**`.env` additions:**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bizfinder
DB_USERNAME=root
DB_PASSWORD=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URL=

FACEBOOK_CLIENT_ID=
FACEBOOK_CLIENT_SECRET=
FACEBOOK_REDIRECT_URL=

TWILIO_SID=
TWILIO_AUTH_TOKEN=
TWILIO_FROM=
```

## Project Structure

```
app/
├── Http/Controllers/
│   ├── Auth/                     # Login, register, verify, reset, Socialite
│   ├── BusinessController.php
│   ├── BusinessOwnerController.php
│   ├── CategoryController.php
│   ├── CustomerController.php
│   ├── DashboardController.php
│   ├── HomeController.php
│   ├── ListingController.php
│   └── SubCategoryController.php
├── Http/Middleware/               # Role-based access control
├── Models/
│   ├── User.php  ·  Listing.php  ·  Review.php
│   ├── Category.php  ·  SubCategory.php
│   └── Country.php  ·  State.php  ·  City.php
resources/views/
routes/web.php
```

## Known Gaps

- Admin "add/edit owner" and "add/edit customer" routes exist but are commented out — only list & delete are live
- Twilio SDK is installed but not yet wired into any controller

## License

Open-sourced software.
