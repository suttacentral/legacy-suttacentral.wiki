# Install MySQL

***Make sure you have a [[firewall installed|Install Firewall]] and properly configured before you install MySQL!!! If you do not, then prepare to no longer have control over your computer.***

## Ubuntu

```sh
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
  mysql-server libmysqlclient-dev
```

## OS X

Install XCode... <https://developer.apple.com/xcode/>

Install Homebrew... <http://mxcl.github.io/homebrew/>

```sh
brew install mysql
ln -sfv /usr/local/opt/mysql/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist
```
