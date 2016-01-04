# Installing LIMA on Ubuntu 14.04

LIMA uses the [Semaphore CI](https://semaphoreci.com/) continuous integration service to build new Ubuntu 14.04 packages for each push to its [Github git repository](https://github.com/aymara/lima). These packages are then uploaded to the [Bintray](https://bintray.com/) binary files distribution platform. 

To install them, you have to install some dependencies:
```bash
$ sudo apt-get install qt5-default libqt5xmlpatterns5 libboost-all-dev
$ wget https://bintray.com/artifact/download/kleag/ubuntu/svmtool%2B%2B-1.1.7-Linux.deb
$ sudo dpkg -i svmtool++-1.1.7-Linux.deb
```

Then, download LIMA packagesfrom: 

[ ![Download](https://api.bintray.com/packages/kleag/ubuntu/lima/images/download.svg) ](https://bintray.com/kleag/ubuntu/lima/_latestVersion)

And install them:
```bash
$ sudo dpkg -i lima*.deb
```

LIMA is then ready to be used. Refer to the [LIMA user manual](LIMA-User-Manual) for instructions.