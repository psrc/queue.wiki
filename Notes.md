# Offline job processing in python/django

http://www.celeryproject.org/

Use rabbitmq or redis, or couchdb, or maybe just the django ORM as a broker between your app and the celery backend.

Relevant in choosing a backend for celery to communicate with: http://stackoverflow.com/questions/9140716/whats-the-advantage-of-using-celery-with-rabbitmq-over-redis-mongodb-or-django

Probably start with the django ORM and move up from there.