### 1. Install Postgres

##### Ubuntu
```sh
$ apt-get install postgresql-9.4
```
##### Mac OSX
```sh
$ brew install postgresql
```
Follow some instruction how to install Postgres via brew [like that](http://www.moncefbelyamani.com/how-to-install-postgresql-on-a-mac-with-homebrew-and-lunchy/).

##### Windows
2. Download [the installer](http://www.postgresql.org/download/windows/)

### Restore Labruska DB schema
3. Create a database named labruska with UTF-8 encoding.

```sh
$ createdb -Opostgres -Eutf8 labruska
```

Restore the empty labruska schema. Schema SQL file can be found at: https://github.com/onikonychev/labruska/db/labruska_schema.sql
```sh
$ psql -d labruska -f labruska_schema.sql
```

