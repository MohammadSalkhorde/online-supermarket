<div align="center">

<img src="./banner.svg" alt="Online Supermarket" width="100%">

![Python](https://img.shields.io/badge/Python-1e293b?style=for-the-badge) ![Django](https://img.shields.io/badge/Django-1e293b?style=for-the-badge) ![MySQL](https://img.shields.io/badge/MySQL-1e293b?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-1e293b?style=for-the-badge) ![Kavenegar SMS](https://img.shields.io/badge/Kavenegar%20SMS-1e293b?style=for-the-badge)

</div>

## Overview

SuperShop is an online supermarket built with Django, with user and admin panels.

## Features

- Registration with SMS verification
- Categories, product attributes, search and filtering
- Shopping cart and order tracking
- Product ratings and comments
- Admin panel for products, orders and users

## Screenshots

<img src="./assets/demo.png" alt="Online Supermarket screenshot" width="100%">

## Quick start

```bash
git clone https://github.com/MohammadSalkhorde/online-supermarket.git
cd online-supermarket
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd shop
python manage.py migrate
python manage.py runserver
```

## Configuration

Create a `.env` file (see `.env.example`):

| Variable | Purpose |
| --- | --- |
| `SECRET_KEY` | Django secret key |
| `DEBUG` | True for local development |
| `ALLOWED_HOSTS` | Comma-separated hosts |
| `DB_NAME` | MySQL database name |
| `DB_USER` | MySQL user |
| `DB_PASSWORD` | MySQL password |
| `DB_HOST` | MySQL host |
| `DB_PORT` | MySQL port |

## License

Released under the [MIT License](./LICENSE).

---

<div align="center">

Built by [**Mohammad Salkhorde**](https://github.com/MohammadSalkhorde), Python Backend Developer

[LinkedIn](https://www.linkedin.com/in/mohammad-salkhorde/) | [Email](mailto:m.salkhorde444@gmail.com)

</div>
