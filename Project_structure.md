
*  Django + PostgreSQL
*  Django Admin 
*  Filtration: django-filter, django-mptt
*  Search: django-haystack + Whoosh
*  API: DRF
*  Telegram bot: telethon
*  Background jobs: Celery + Redis
*  Frontend: Django Templates + HTMX + Alpine.js (или SPA на DRF API)

```
# Web framework (stable and scalable)
django==5.1.2 

# Database driver
psycopg2-binary==2.9.9

# Authentication/Registration via Telegram
django-allauth==0.63.6

# Filtering
django-filter==24.3

# Hierarchical categorization
django-mptt==0.16.0

# Search
django-haystack==3.3.0
whoosh==2.7.4

# API
djangorestframework==3.15.2

# Telegram bot
telethon>=1.0

# Async task queue (опционально)
celery==5.4.0
redis==5.1.1

# Testing
pytest==8.3.3

# Images
Pillow>=10.2

```

Structure:

```
mko_bazuna/
├── backend/
│   ├── config/			# settings, urls, asgi, wsgi
│   │   ├── settings/
│   │   │   ├── base.py
│   │   │   ├── dev.py
│   │   │   └── prod.py
│   │   ├── urls.py
│   │   └── asgi.py
│   │
│   ├── apps/
│   │   ├── users/		# auth, roles
│   │   ├── ads/		# объявления
│   │   ├── categories/		# категории объявлений
│   │   ├── locations/		# страны/ города 
│   │   ├── moderation/		# правила и статусы
│   │   ├── search/		# haystack / whoosh
│   │   ├── api/
│   │        ├── __init__.py
│   │        ├── urls.py
│   │        ├── serializers/
│   │        ├── ad.py
│   │        ├── category.py
│   │        └── user.py
├── views/
│   ├── ads.py
│   ├── search.py
│   └── auth.py
└── permissions.py
│   │   ├── telegram/
│   │   └── core/		# utils, mixins, base models
│   │
│   ├── templates/
│   │   ├── layouts/
│   │   ├── components/
│   │   └── pages/
│   │
│   ├── static/
│   │   ├── htmx/
│   │   └── alpine/
│   │
│   └── manage.py
│
├── telegram/			# telegram bot entrypoint
│   ├── handlers/
│   ├── parsers/
│   ├── filters/
│   └── main.py
├── media/
│   └── ads/
├── docker/
├── docs/
├── tests/
├── .env.example
├── docker-compose.yml
├── requirements.txt
└── README.md
```