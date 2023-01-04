# Setting up a local development environment
## Set up the code base
```
git clone git@github.com:National-Forestry-Authority/forests.git
cd forests
ddev start
ddev composer install
```
## Import the database
Copy a recent database backup to .ddev/import-db/postgresql.db.sql. Then:
```
ddev ssh
psql -U db -c 'DROP SCHEMA public CASCADE; CREATE SCHEMA public; GRANT ALL ON SCHEMA public TO db; GRANT ALL ON SCHEMA public TO public;'
psql -U db db < /mnt/ddev_config/import-db/postgresql.db.sql
```
## Log in
```
ddev drush cr
ddev drush uli
```
