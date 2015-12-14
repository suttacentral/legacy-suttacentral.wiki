We use a fork of the Pootle translation software, with inhouse changes.
https://github.com/suttacentral/pootle

# The Pootle Installation Odyssey

>DISCLAIMER: The process of installing pootle may induce thoughts of suicide and cause temporary insanity and/or permanent psychological damage. These instructions are designed to minimize the possibility of such an eventuality.

We will install Pootle into ~/pootle, if the folder `pootle` already exists I suggest removing it or renaming it to something else (i.e. `mv pootle pootle.old`)

```bash
cd ~
git clone git@github.com:suttacentral/pootle.git
```
(You can also clone from HTTPS of course)

## Install redis-server

Pootle2.7 requires redis, for newer versions of Ubuntu the repository version should suffice:
```bash
sudo apt-get install redis-server
sudo service redis-server start
```

## Install MariaDB (If needed)
Install via instructions at:
https://downloads.mariadb.org/mariadb/repositories
And also run:
sudo apt-get install libmariadbclient-dev

## Setup a python environment

Pootle uses python >= 2.7 < 3, it is assumed that pyenv is already installed and configured.
```bash
cd pootle
pyenv install 2.7.10
pyenv virtualenv 2.7.10 pootle
pyenv local pootle

# Install dependencies for python packages
sudo apt-get install libjpeg-dev

# Install Python Dependencies
pip install -r requirements/dev.txt
pip install MySQL-python python-Levenshtein

# Install Pootle into local python environment in editable mode
pip install -e .
```

## Setup MySQL Database

(you can of course use MariaDB - in this case install using instructions here - https://downloads.mariadb.org/mariadb/repositories)

First get a MySQL prompt
```bash
sudo mysql -u root -p  # You will be asked for the MySQL root password to log in
```

If you have previously installed Pootle, do some cleanup:
```sql
DROP DATABASE pootledb;
```

And then create the database:
```sql
CREATE DATABASE pootledb CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
GRANT ALL PRIVILEGES ON pootledb.* TO pootle@localhost IDENTIFIED BY 'secret';
FLUSH PRIVILEGES;
```
Hit ctrl-d to exit the MySQL prompt.

Next we generate a local configuration file for use with MySQL, note that this is configured for performance not debugging!
```bash
pootle init --db mysql --db-name pootledb --db-user pootle --config pootle/settings/90-local.conf
```

Edit the created file `pootle/settings/90-local.conf`, set the password field under databases to match what was used when running the SQL command, and then add the following lines to the end of the file:
```text
AMAGAMA_URL = ''
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
SILENCED_SYSTEM_CHECKS = [
    'pootle.W010', # DEFAULT_FROM_EMAIL has default setting
    'pootle.W011', # POOTLE_CONTACT_EMAIL has default setting
]
```

## Install/Upgrade Node and Install Assets

Pootle2.7 uses nodejs for assets compilation (primarily to make the environment setup more arduous), it requires npm >= 1.4.3, which is generally newer than the npm version available in Ubuntu repository.

I suggest installing nodejs from the [nodesource PPA](https://github.com/nodesource/distributions):

```bash
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
sudo apt-get install -y nodejs
```

With an up to date npm, you can now run `make assets`
```bash
cd ~/pootle
make assets
```

This performs a series of steps which should result in all the required assets being generated.

## Prepare the database and stuff

```bash
./manage.py migrate
./manage.py initdb
./manage.py refresh_stats
```

You wont have a user, so create a super user:
```bash
./manage.py createsuperuser <name>

# And then verify the new user
./manage.py verify_user <name>
```


You should now be able to run Pootle:
```bash
./manage.py start
```

I suggest the first thing to do after logging is, is go to Admin->Projects, and select the Terminology project and delete it! Pootle2.7 can be a little unresponsive and reducing the project weight is a good way to make it more responsive.