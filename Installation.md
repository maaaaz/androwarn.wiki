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
$ sudo apt-get install python python-jinja2 git
```

2. Download the latest Chilkat module on https://www.chilkatsoft.com/python.asp, according to your architecture (32 or 64 bits) and your python version (2.5, 2.6, 2.7, 3.0, 3.1, 3.2)
```
$ wget https://www.chilkatsoft.com/download/chilkat-9.3.1-python-2.6-i686-linux.tar.gz
$ tar xvf chilkat-9.3.1-python-2.6-i686-linux.tar.gz
$ mv usr/local/lib/python2.6/site-packages/* /usr/local/lib/python2.6/dist-packages
```
_For some obscure reasons, putting the chilkat files in the `/usr/local/lib/python2.6/site-packages` directory does not work on Debian squeeze, that's why I'm putting them in the `/usr/local/lib/python2.6/dist-packages` directory_

If you don't have the proper rights to write to the `/usr` directory, you can simply put the freshly extracted `_chilkat.so` and `chilkat.py` files in the `androwarn/search/manifest` folder.

3. Download Androwarn source code:
```
$ git clone https://github.com/maaaaz/androwarn.git
```

Running Androwarn
-------------
After a successful installation of all the dependencies:
```
$ python androwarn.py -h
Usage: androwarn.py [options]

Options:
  -h, --help            show this help message and exit
  -i INPUT, --input=INPUT
                        APK file to analyze
  -v VERBOSE, --verbose=VERBOSE
                        Verbosity level { 1-3 } (ESSENTIAL, ADVANCED, EXPERT)
  -r REPORT, --report=REPORT
                        Report type { txt, html }
  -d, --display-report  Display analysis results to stdout
  -L LOG_LEVEL, --log-level=LOG_LEVEL
                        Log level { DEBUG, INFO, WARN, ERROR, CRITICAL }
  -n, --no-connection   Disable lookups on Google Play
```

```
$ python androwarn.py -i SampleApplication/bin/SampleApplication.apk -v 3 -r html -n
[+] Analysis successfully completed and HTML file report available './Report/com.androwarn.sampleapplication.html'
```
Go in the `Report` directory and open the file report `com.androwarn.sampleapplication.html` in your favorite web browser :)
That's all folks !