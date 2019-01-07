If Heroku is acting up and doesn't migrate the databases correctly, which can be checked by running 

```
heroku pg:psql
\dt
```

then simply run the following command to migrate the database from the schema into Heroku

```
heroku run rake db:migrate
```