<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [TL;DR](#tldr)
- [Introducing LIMA, The Libre Multilingual Analyzer, a Natural Language Processing (NLP) toolkit](#introducing-lima-the-libre-multilingual-analyzer-a-natural-language-processing-nlp-toolkit)
  - [FEATURES](#features)
  - [DOWNLOAD and INSTALLATION](#download-and-installation)
  - [DOCUMENTATION](#documentation)
  - [CREDITS](#credits)
  - [LICENCE](#licence)
  - [CONTACT](#contact)
  - [REFERENCES](#references)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

[![Build status](https://ci.appveyor.com/api/projects/status/tyj7jgks2cxx94w9?svg=true)](https://ci.appveyor.com/project/kleag/lima)
![GitHub Action Workflow status](https://github.com/aymara/lima/actions/workflows/build.yml/badge.svg)

![LIMA logo](https://github.com/aymara/lima/raw/master/pics/lima-logo.png)

# TL;DR

LIMA python bindings are currently available under **Linux only** (x86_64).

Under Linux with python >= 3.7 and < 4, and **upgraded pip**:

At time of writing, the current version cannot be installed using pip because
the generated Python Wheel is larger than the limit. We are waiting for a
validation of our demand for a higher limit. That's why instructions below
ask you to download yourself the wheel and install it from your filesystem.

```bash
# Upgrading pip is fundamental in order to obtain the correct LIMA version
$ pip install --upgrade pip
$ wget https://github.com/aymara/lima-python/releases/download/continuous/aymara-0.5.0b6-cp37-abi3-manylinux_2_28_x86_64.whl
$ pip install ./aymara-0.5.0b6-cp37-abi3-manylinux_2_28_x86_64.whl
$ lima_models.py -l eng
# Either simply use the lima command to produce an analysis of a file in CoNLLU format:
$ lima <path to the file to analyse>
# Or use the python API:
$ python
>>> import aymara.lima
>>> nlp = aymara.lima.Lima("ud-eng")
>>> doc = nlp('Hello, World!')
>>> print(doc[0].lemma)
hello
>>> print(repr(doc))
1       Hello   hello   INTJ    _       _               0       root    _       Pos=0|Len=5
2       ,       ,       PUNCT   _       _               1       punct   _       Pos=5|Len=1
3       World   World   PROPN   _       Number:Sing     1       vocative        _       Pos=7|Len=5
4       !       !       PUNCT   _       _               1       punct   _       Pos=12|Len=1
```


# Introducing LIMA, The Libre Multilingual Analyzer, a Natural Language Processing (NLP) toolkit

LIMA is a multilingual linguistic analyzer developed by the [CEA LIST](http://www-list.cea.fr/en), [LASTI laboratory](http://www.kalisteo.fr/en/index.htm) (French acronym for Text and Image Semantic Analysis Laboratory). LIMA is Free Software, available under the MIT license.

LIMA has [state of the art performance for more than 60 languages](https://github.com/aymara/lima-models/blob/master/eval.md) thanks to its recent deep learning (neural network) based modules. But it includes also a very powerful rules based mechanism called ModEx allowing to quickly extract information (entities, relations, events…) in new domains where annotated data does not exist.

A commercial version is available, completed with modules useful to some CEA LIST industrial partners. The commercial version is available directly from CEA LIST through R&D partnerships or through other partners with offers including support and adaptation to one's needs.

We welcome external contributions in the form of comments, suggestions, bug reports, bugs corrections, resources, etc. However, let note that before merging your contributions, we will ask you to sign a Copyright Assignment Agreement in order to allow the proper functioning of the dual licensing model.

## FEATURES
- performant and powerful C++ backend;
- easy to use native python binding (see [TL;DR](#tldr) above);
- easy to use simple GUI;
- tokenization;
- morphologic analysis including:
  - full-form dictionaries;
  - hyphen-words splitting;
  - concatenated words splitting (we're,...);
  - idiomatic expression recognizing;
  - part of speech tagging (deep-learning based with state of the art performance. Two other taggers are available for some languages: The LIMA legacy one, which is a little bit less performant but very useful for resources development, and a [SVMTool](http://www.lsi.upc.edu/~nlp/SVMTool/)++-based one;
- Named Entities Recognition (standard rule-based and neural network-based);
- coreference resolution;
- parsing (neural network-based with state of the art performance and the old surface rule-based dependency parsing);
- semantic analysis (disambiguation and semantic role labeling);
- regression testing;
- evaluation tools.

## DOWNLOAD and INSTALLATION

The easiest way to use LIMA is through its native python binding (see [TL;DR](#tldr) above). We provide a Docker container and also packages for several different GNU/Linux versions (as of 05/04/2024, Debian 12 and Ubuntu 22.04, but you must check what is available at the time of your download). There is finally instructions for building from the source code under GNU/Linux:

* [Native python binding](#tldr)
* [Docker container](Install-a-Docker-container)
* [Packages for various Linux distributions](Install-Linux-packages)
* [Packages for MS Windows 64](install-windows64-packages)
* [Building from source code](install-source-code)

LIMA is known to work under macOS, but there is currently no working binary package available. A CircleCI build runs and produce [a package](https://output.circle-artifacts.com/output/job/08017df8-9591-42ff-a9bf-1e22139ea664/artifacts/0/lima-3.0.0+-Darwin.dmg) but it is does not work.

Thes [Microsoft Windows build](https://github.com/aymara/lima/actions/runs/8949362526/job/24583579106) is currently broken.

## DOCUMENTATION

* The [[LIMA User Manual]];
* The [[LIMA Python User Manual]] to use the LIMA python modules and API (including new libtorch-based models);
* Explanation on the [[Linguistic Processing Steps]] in LIMA;
* Explanation on [[Linguistic Processing Steps Not Included in the AGPL version of LIMA]].

## LICENCE
LIMA is available under the MIT license. A commercial version exists too.

## CREDITS
LIMA uses several open source libraries and linguistic resources. See the COPYING file for details.

## CONTACT
For any discussion, please open a GitHub issue.

You can also contact directly [the LIMA maintainer](mailto:gael DOT de-chalendar AT cea DOT fr)

<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create', 'UA-48448560-1', 'github.com');ga('send', 'pageview');</script>
