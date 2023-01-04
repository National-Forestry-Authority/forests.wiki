# Setting up a local development environment
## Clone the git repository
```
git clone git@github.com:National-Forestry-Authority/forests.git
cd forests
```
## Import the database
```
ddev start
ddev pgsql_import
```