# SuttaCentral Developer Setup

## 1. Install Dependencies

- [[Install MySQL Server|Install MySQL]]
- [[Install Python 3.3|Install Python]]
- [[Install virtualenv|Install virtualenv]]
- Install zip and 7-zip (e.g., `apt-get install -y zip unzip p7zip-full`)
- (Optional) [[Install Apache & PHP|Install Apache PHP]]

## 2. Clone Repository

```sh
cd path/to/working/directory
git clone git@git.suttacentral.net:suttacentral.git
cd suttacentral
git clone git@git.suttacentral.net:suttacentral-text.git text
```

## 3. Create a virtualenv

```sh
mkvirtualenv -p `which python3.3` suttacentral
```

## 4. Install Python Requirements

```sh
workon suttacentral
pip install -r requirements.txt
```

## 5. Edit Configuration

Copy `local.conf-example` to `local.conf` and edit accordingly. If you're
starting from scratch, you probably don't need edit anything as the
defaults are suitable.

## 6. Setup Database

```sh
make create-db-user
make setup-db-auth
make fetch-db-export
make create-db
make load-db
```

If prompted, enter the MySQL root password for your local machine. If you never set one, it's probably blank (i.e., press enter/return).

## 7. (Optional) Setup Apache & PHP

*This is only necessary if you're doing PHP development.*

Create an Apache config for your local environment; something like:

```apache
  <VirtualHost *:80>
    ServerName suttacentral.local
    DocumentRoot /path/to/suttacentral/php
    <Directory /path/to/suttacentral/php>
      AllowOverride all
      Order allow,deny
      Allow from all
    </Directory>
  </VirtualHost>
```

Copy `php/includes/db.inc.php-example` to `php/includes/db.inc.php` and update it accordingly. Then restart Apache with `sudo apachectl restart`.
