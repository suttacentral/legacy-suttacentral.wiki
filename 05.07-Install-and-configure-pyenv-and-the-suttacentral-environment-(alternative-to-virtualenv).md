pyenv is an alternative to virtualenv, pyenv is designed for installing python to the $HOME folder and does not depend on python.

Install git
`sudo apt-get install git`

Install pyenv
`git clone git://github.com/yyuu/pyenv.git ~/.pyenv`

Install pyenv virtualenv
`git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv`

Add the following to ~/.bashrc

```bash
export PYENV_ROOT="${HOME}/.pyenv"

if [ -d "${PYENV_ROOT}" ]; then
    export PATH="${PYENV_ROOT}/bin:${PATH}"
    eval "$(pyenv init -)"
fi
```

When you use pyenv it will download and compile a copy of python which is unique to the environment. This is useful as the distribution python might be outdated.

Install build dependencies
`sudo apt-get install zlib1g-dev libncurses5-dev libreadline-dev libssl-dev libbz2-dev libsqlite3-dev tk-dev libgdbm-dev`

Install python3.4 (3.4 has superior virtual environment support)
`pyenv install 3.4.1`

Create a virtual environment for sutta central
`pyenv virtualenv suttacentral`

Specify that the sutta central project is to use that virtual environment
```bash
cd ~/suttacentral
pyenv local suttacentral
```

You can manually activate the virtual environment by entering:
`pyenv activate suttacentral`

But by setting `pyenv local` you don't need to perform this step unless you want to use the suttacentral environemnt outside the suttacentral folder hierarchy.


Install package dependencies
`sudo apt-get install libxml2-dev libxslt1-dev `

Use pip to download and install all required python packages
`pip install -r requirements.txt`

Note that the .pyenv folder can be zipped up and copied to another user account or sometimes even other linuxes (depending on library compatibility), easily duplicating the environment. This works because it is contained entirely within the home folder and has no symlinks to system files.