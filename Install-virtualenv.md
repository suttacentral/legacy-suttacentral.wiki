# Install virtualenv

```sh
sudo easy_install virtualenv
sudo easy_install virtualenvwrapper
```

## User Setup

For each user account that will be using virtualenv:

```sh
mkdir ~/.virtualenvs
echo 'export WORKON_HOME=$HOME/.virtualenvs' >> ~/.bashrc
echo "source `which virtualenvwrapper.sh`" >> ~/.bashrc
source ~/.bashrc
```
