# SuttaCentral Developer Setup

## 1. Install Dependencies

- [[Install MySQL Server|Install MySQL]]
- [[Install Python 3.3|Install Python]]
- [[Install virtualenv|Install virtualenv]]
- Install zip and 7-zip (e.g., `apt-get install -y zip unzip p7zip-full`)

## 2. Clone Repository

```sh
cd path/to/working/directory
git clone git@github.com:suttacentral/suttacentral.git suttacentral
cd suttacentral
git clone git@github.com:suttacentral/suttacentral-text.git text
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
starting from scratch, you don't need edit anything as the defaults are
suitable.

## 6. Setup Database

```sh
make setup-db-auth
make create-db-user
make reset-db
```

If prompted, enter the MySQL root password for your local machine. If you never set one, it's probably blank (i.e., press enter/return).

## 7. Test

Run the server:

```sh
make server
```

Then browse to <http://localhost:8800/>.
