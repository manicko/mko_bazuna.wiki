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