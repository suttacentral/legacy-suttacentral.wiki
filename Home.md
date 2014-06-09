# SuttaCentral Wiki Home

## Getting Started

- [[1st Time Setup|Setup]]
- [[Tasks & Commands|Tasks]]

Also, feel free to join the
[SuttaCentral discussion group](https://groups.google.com/forum/#!forum/suttacentral)
and/or the
[SuttaCentral development discussion group](https://groups.google.com/forum/#!forum/suttacentral-dev).

## Git Workflow
- [Working with the git repositories](https://github.com/suttacentral/suttacentral/wiki/Git-repositories-and-how-to-work-with-them)
- [[Branching]]

**...more TBD...**

## Editing the Wiki

Feel free to make changes via Github.

If you wish to make changes on your local machine via [[Git|Install Git]],
you can use [Gollum](https://github.com/gollum/gollum). You will first need
[[Ruby|Install Ruby]] installed. Then:

```sh
sudo apt-get install -y libxslt1-dev libxml2-dev # Ubuntu only
cd path/to/working/directory
git clone git@git.suttacentral.net:wiki.git
cd wiki
bundle # installs the required Ruby gems
gollum # starts the wiki server
```

Then point your browser to <http://localhost:4567/>.

## Installation Notes

- [[Install Firewall]]
- [[Install Git]]
- [[Install MySQL]]
- [[Install Python]]
- [[Install Ruby]]
- [[Install virtualenv]]
