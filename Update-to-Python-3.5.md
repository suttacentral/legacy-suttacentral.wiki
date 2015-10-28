Update pyenv:
```bash
cd ~/.pyenv 
git pull
```

Install python 3.5
```
pyenv install 3.5.0
```

Remove old virtualenv:
```bash
pyenv uninstall suttacentral
```

Create new virtualenv:
```bash
pyenv virtualenv 3.5.0 suttacentral
```

Update from requirements:
```bash
cd ~/suttacentral
git pull
pip install -r requirements.txt
```

Remove old python versions:
```bash
# Run this to get a list of installed versions
pyenv versions
# Then remove the old version(s) of python which are listed i.e.
pyenv uninstall 3.4.3
```