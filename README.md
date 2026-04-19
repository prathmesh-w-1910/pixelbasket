# ShoppinglyX

> A clean and colorful Django e-commerce project with authentication, cart management, profile addresses, and order flow.

![Django](https://img.shields.io/badge/Django-3.1.5-0c4b33?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776ab?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003b57?style=for-the-badge&logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/Status-Student%20Project-ff6b35?style=for-the-badge)

## Why This Repo Stands Out

ShoppinglyX is a student-built shopping platform designed to feel like a complete mini storefront instead of a basic CRUD demo. It includes customer onboarding, category browsing, cart interactions, checkout flow, and order tracking in a single Django project.

## Core Features

- User registration, login, logout, and password management
- Home page with product categories and featured catalog items
- Product detail pages with add-to-cart flow
- Cart quantity updates using AJAX endpoints
- Customer profile and address management
- Checkout and order placement flow
- Media-backed product images for a more realistic storefront

## Tech Stack

| Layer | Tools |
| --- | --- |
| Backend | Django 3.1.5, Python |
| Database | SQLite3 |
| Frontend | HTML, CSS, Bootstrap, JavaScript |
| Media | Pillow |

## Project Structure

```text
shoppinglyx/
|-- app/                  # Main store app: models, views, templates, static files
|-- media/                # Product images and uploaded media
|-- shoppinglyx/          # Django project settings and root URLs
|-- db.sqlite3            # Sample local database
|-- manage.py
`-- req.txt
```

## Run Locally

```bash
git clone <your-repo-url>
cd shoppinglyx
python -m venv venv
venv\Scripts\activate
pip install -r req.txt
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/`

## Environment Variables

This project now supports environment-based settings for cleaner public sharing.

### PowerShell example

```powershell
$env:DJANGO_SECRET_KEY="replace-me"
$env:DJANGO_DEBUG="True"
$env:DJANGO_ALLOWED_HOSTS="127.0.0.1,localhost"
python manage.py runserver
```

## Demo Flow

1. Register a new account
2. Browse products by category
3. Add items to cart
4. Update quantities in cart
5. Save address details
6. Complete checkout and view placed orders

## Notes

- `db.sqlite3` and `media/` are kept in the project so the demo can remain easy to run locally.
- The checkout flow is project-ready and can be extended with a live payment gateway if needed.

## Future Improvements

- Integrate a real payment gateway
- Add product search and sorting
- Build admin analytics dashboard
- Improve test coverage
- Add deployment configuration

## Author

Built by Prathmesh as a Django mini project.
