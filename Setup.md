# SuttaCentral Developer Setup

## 1. Install Dependencies

- [[Install Python 3.3|Install Python]]
- [[Install virtualenv|Install virtualenv]]
- Install zip and 7-zip (e.g., `apt-get install -y zip unzip p7zip-full`)

## 2. Clone Repository

```sh
cd path/to/working/directory
git clone git@github.com:suttacentral/suttacentral.git suttacentral
cd suttacentral
git clone git@github.com:suttacentral/suttacentral-data.git data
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

Copy `local.conf-example` to `local.conf`. You probably don't need edit
anything as the defaults are suitable.

## 6. Run the Server

Run the server:

```sh
invoke server
```

Then browse to <http://localhost:8800/>.
