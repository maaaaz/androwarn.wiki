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
$ wget http://www.chilkatsoft.com/download/chilkat-9.4.0-python-2.6-i686-linux.tar.gz
$ tar xvf chilkat-9.4.0-python-2.6-i686-linux.tar.gz
$ mv usr/local/lib/python2.6/site-packages/* /usr/local/lib/python2.6/dist-packages
```
_For some obscure reasons, putting the chilkat files in the `/usr/local/lib/python2.6/site-packages` directory does not work on Debian squeeze, that's why I'm putting them in the `/usr/local/lib/python2.6/dist-packages` directory_. 
If you can't write into the`/usr` directory, simply drop the freshly extracted`_chilkat.so` and `chilkat.py` files into `androwarn/search/manifest`.  
3. Download Androwarn source code:
```
$ git clone https://github.com/maaaaz/androwarn.git
```

All-in-One Virtual Machine
--------------------------
If you are still having some troubles to make Androwarn work, you can use the following Virtual Machine OVA file consisting of a fully functional androwarn installation along with its dependencies. You can then import the OVA file in VirtualBox or VMWare.  
The VM is hosted on [sourceforge](http://sourceforge.net/projects/androwarn/files/Debian%20-%20Androwarn%20VM):  
`http://sourceforge.net/projects/androwarn/files/Debian - Androwarn VM/`

You can find the Androwarn folder in the root directory:
```
/root/androwarn
```

Dependencies to Androwarn are in the following versions:
* Python 2.6.6
* Jinja2 2.5.5
* Chilkat 9.4.0

This VM instance is based on a stable Debian Squeeze:
```
$ uname -a
Linux Androwarn 2.6.32-5-686 #1 SMP Mon Feb 25 01:04:36 UTC 2013 i686 GNU/Linux
```
```
$ lsb_release -d
Description:    Debian GNU/Linux 6.0.7 (squeeze)
```

Credentials for both `root` and `debian` users are:
```
root:root
debian:debian
```

No graphical manager is installed.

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