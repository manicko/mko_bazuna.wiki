```
django==5.1.2  # Core framework
psycopg2-binary==2.9.9  # Для PostgreSQL
django-allauth==0.63.6  # Регистрация с Telegram/phone
django-filter==24.3  # Фильтры по категориям/городам
django-mptt==0.16.0  # Иерархическая категоризация
django-haystack==3.3.0  # Гибкий поиск
whoosh==2.7.4  # Локальный search backend для MVP
djangorestframework==3.15.2  # API для Telegram интеграции
telethon  # Бот для размещения объявлений
celery==5.4.0  # Опционально для async задач (фильтры объявлений)
redis==5.1.1  # Для Celery (если используем)
pytest==8.3.3  # Тесты для надежности
pydantic

```