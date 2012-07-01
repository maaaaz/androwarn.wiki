How to install Androwarn.

Getting Androwarn
-----------------
Clone the github repository: 
```
$ git clone https://github.com/maaaaz/androwarn.git
```

Guided install on Ubuntu/Debian
----------------------
1. Install python, jinja2, git and mercurial development packages on your host:
```
$ sudo apt-get install python python-setuptools python-jinja2 git mercurial
```

2. Download the latest Chilkat module on https://www.chilkatsoft.com/python.asp
For a 32 bits architecture, python2.6 environment, 
```
$ wget https://www.chilkatsoft.com/download/chilkat-9.3.1-python-2.6-i686-linux.tar.gz
$ tar xvf chilkat-9.3.1-python-2.6-i686-linux.tar.gz
$ mv usr/local/lib/python2.6/site-packages/* /usr/local/lib/python2.6/dist-packages
```
_For some obscure reasons, putting the chilkat files in the `/usr/local/lib/python2.6/site-packages` directory hasn't worked on my debian squeeze, that's why I'm putting them is the `/usr/local/lib/python2.6/dist-packages` directory_
2. Download the latest networkx module
```
$ hg clone http://networkx.lanl.gov/hg/networkx
$ cd networkx
$ sudo python setup.py install
```
4. Download Androwarn's sources:
```
$ git clone https://github.com/maaaaz/androwarn.git
```