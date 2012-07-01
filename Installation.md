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

2. Download the latest Chilkat module on https://www.chilkatsoft.com/python.asp, according to your architecture (32 or 64 bits) and your python version (2.5, 2.6, 2.7, 3.0, 3.1, 3.2)
```
$ wget https://www.chilkatsoft.com/download/chilkat-9.3.1-python-2.6-i686-linux.tar.gz
$ tar xvf chilkat-9.3.1-python-2.6-i686-linux.tar.gz
$ mv usr/local/lib/python2.6/site-packages/* /usr/local/lib/python2.6/dist-packages
```
_For some obscure reasons, putting the chilkat files in the `/usr/local/lib/python2.6/site-packages` directory does not work on Debian squeeze, that's why I'm putting them in the `/usr/local/lib/python2.6/dist-packages` directory_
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

Run Androwarn
-------------
After a successful installation of all the dependencies
```
$ python androwarn.py -h
Usage: androwarn.py [options]

Options:
  -h, --help            show this help message and exit
  -i INPUT, --input=INPUT
                        APK file to analyze
  -v VERBOSE, --verbose=VERBOSE
                        Verbosity level { 1-3 }  ( ESSENTIAL, MODERATE,
                        ADVANCED, EXPERT )
  -r REPORT, --report=REPORT
                        Report type { txt, html, pdf }
  -L LOG_LEVEL, --log-level=LOG_LEVEL
                        Log level { DEBUG, INFO, WARN, ERROR, CRITICAL }
  -n NO_CONNECTION, --no-connection=NO_CONNECTION
                        Disable lookups on Google Play
```

```
$ python androwarn.py -i SampleApplication/bin/SampleApplication.apk -v 3 -r html -n
[+] Analysis successfully completed and HTML file report available './Report/com.androwarn.sampleapplication.html'
```
Go in the `Report` directory and open the file report `com.androwarn.sampleapplication.html` in your prefered web browser :)
That's all folks !