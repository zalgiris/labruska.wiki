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

### Download the code
Preferred directory `/var/www/labruska`, but choose any you like.

```sh
$ git clone git@github.com:onikonychev/labruska.git
```

### Restore Labruska DB schema
3. Create a database named labruska with UTF-8 encoding.

```sh
$ createdb -Opostgres -Eutf8 labruska
```

Restore the empty labruska schema.
```sh
$ psql -d labruska -f ./labruska/db/labruska_schema.sql
```

