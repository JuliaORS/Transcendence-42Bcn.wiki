## Created Tables

> In Django there is a default User table that comes from `django.contrib.auth` app (you can see it in INSTALLED_APPS in settings.py). It has all fields we needed (nickname, password, email, name) and even more, so we don't need to create it manually.
* Game Table – **id** field that is created by django automatically, **date** that is set automatically, **player1** and **player2** that are foreign keys and player1 must be a winner, **score_player1** and **score_player2** that are scores in the end of the game, **tournament_id** that is filled if this game is a part of the tournament or is set to -1 as deafult.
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
4. Inspect Specific Table (for example to see all fields it has):
```
\d table_name_from_list_above
```

### How to View Data Stored in a Table

* **View all the rows in a table:**
```
SELECT * FROM table_name;
```
> Do not forget the semicolon!!!
* **View specific columns:**
```
SELECT col_1, col_2 FROM table_name;
```
* **Filter data:** For example, to find a user with a specific username:
```
SELECT * FROM auth_user WHERE username = 'example_user';
```
* **Limit the results:**
```
SELECT * FROM table_name LIMIT 5;
```