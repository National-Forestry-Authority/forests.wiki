# Setting up a local development environment
## Set up the code base
```
git clone git@github.com:National-Forestry-Authority/forests.git
cd forests
ddev composer install
```
## Import the database
```
ddev start
ddev pgsql_import
```