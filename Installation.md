### Install Postgres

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
Download [the installer](http://www.postgresql.org/download/windows/)

### Restore labruska db schema
Create a database named labruska with UTF-8 encoding.

```sh
$ createdb -Opostgres -Eutf8 labruska
```

Restore the empty labruska schema. Schema SQL file can be found at: https://github.com/onikonychev/labruska/db/labruska_schema.sql
```sh
$ psql -d labruska -f labruska_schema.sql
```

### Install NPM module
Install labruska or just include it into your `package.json`
```sh
$ npm install -g labruska
```

### Initialize your e-store
After installing NPM module labruska you'll have `labruska` command. Execute the command and follow the instructions. Don't forget to add your domain to /etc/hosts
```sh
$ labruska initstore
Store domain [labruska.local]:
Store name [My first store]:
Congratulations! Your store is ready!
```

### That's it!
Now your website can have a power of Labruska e-store.
