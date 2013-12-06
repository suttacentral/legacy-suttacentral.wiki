# SuttaCentral Wiki Home

- [[SuttaCentral Developer Setup|SuttaCentral Dev Setup]]
- [[Tasks & Commands|Tasks]]
- [[Install Apache & PHP|Install Apache PHP]]
- [[Install Firewall]]
- [[Install Git]]
- [[Install MySQL]]
- [[Install Python]]
- [[Install Ruby]]
- [[Install virtualenv]]

## Editing the Wiki Locally

To read/edit this documentation locally, make sure you have [[Git|Install Git]] and [[Ruby|Install Ruby]] installed, and then:

```sh
sudo apt-get install -y libxslt1-dev libxml2-dev # Ubuntu only
cd path/to/working/directory
git clone git@git.suttacentral.net:wiki.git
cd wiki
bundle # installs the required Ruby gems
gollum # starts the wiki server
```

You can browse and edit the wiki at <http://localhost:4567>. See [[Git Howto]] for more information on how to keep your local wiki in sync with the master wiki.
