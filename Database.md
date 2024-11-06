## Created Tables

> In Django there is a default User table that comes from `django.contrib.auth` app (you can see it in INSTALLED_APPS in settings.py). It has all fields we needed (nickname, password, email, name) and even more, so we don't need to create it manually.
* Game Table (needs to be created)
* Tournament Table – **id** field that is created by django automatically, **player** field as a foreign key that is linked with User table, **score** field as a float number (in %).

## How to Inspect Tables

1. Enter to the db container:
```
docker exec -it db-postgres bash
```
2. Connect to PostgreSQL:
```
psql -U admin -d transcendence
```
3. List tables:
```
\dt
```
4. Inspect Specific Table:
```
\d table_name_from_list_above
```

### to be continued...
