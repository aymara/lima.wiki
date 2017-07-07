<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing LIMA on Microsoft Windows](#installing-lima-on-microsoft-windows)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Installing LIMA on Microsoft Windows

LIMA uses the [Appveyor CI](https://ci.appveyor.com/) continuous integration service to build new Microsoft Windows 64 bits packages for each push to its [Github git repository](https://github.com/aymara/lima). These packages are then uploaded to the [Bintray](https://bintray.com/) binary files distribution platform. 

To install them, download LIMA packagesfrom: 

[ ![Download](https://api.bintray.com/packages/kleag/windows64/lima/images/download.svg) ](https://bintray.com/kleag/windows64/lima/_latestVersion)

And install them.

Before running LIMA, you must install a necessary dependency, [Python 3](https://www.python.org/ftp/python/3.5.2/python-3.5.2-amd64.exe) and then, add the path to the python library to the Windows path. Find where python is installed and then follow e.g. [these instructions](http://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/) to find how to edit the PATH environment valiable.

LIMA is then ready to be used. Refer to the [LIMA user manual](LIMA-User-Manual) for instructions.

Note that the Windows port ans the packaging are quite new and untested, so problems will occur ! Please report them.