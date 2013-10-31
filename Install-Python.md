# Install Python

## Ubuntu

```sh
sudo apt-get install -y build-essential python python-setuptools \
  python-dev python3.3 python3.3-dev
```

## Ubuntu <= 12.04 

```sh
sudo apt-get install -y python-software-properties
sudo add-apt-repository -y ppa:fkrull/deadsnakes
sudo apt-get update
sudo apt-get install -y build-essential python python-setuptools \
  python-dev python3.3 python3.3-dev
```

## OS X

Install XCode... <https://developer.apple.com/xcode/>

Install Homebrew... <http://mxcl.github.io/homebrew/>

```sh
brew install python3
```
