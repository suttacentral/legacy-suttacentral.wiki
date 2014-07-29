# Install virtualenv

```sh
sudo easy_install pip
sudo pip install virtualenv virtualenvwrapper
```

## User Setup

For each user account that will be using virtualenv:

```sh
mkdir ~/.virtualenvs
echo 'export WORKON_HOME=$HOME/.virtualenvs' >> ~/.bashrc
echo "source `which virtualenvwrapper.sh`" >> ~/.bashrc
source ~/.bashrc
```
