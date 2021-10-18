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

![LIMA logo](https://github.com/aymara/lima/raw/master/pics/lima-logo.png)

# TL;DR

Under GNU/Linux, with a user having the rights to run docker commands and the possibility to install Python packages using `pip`:

```bash
# check docker access
$ docker ps
# if there is no error here, then proceed with the installation using pip
$ pip install aymara
# then run the Lima python client:
$ python
>>> import aymara.lima
>>> l = aymara.lima.Client(host='localhost', port='8080')
>>> sentences = l.analyzeText('Hello, World!', lang='eng', pipeline='deep')
>>> print(sentences[0][0].lemma)
hello
>>> print(sentences.conll())
>>> sentences = l.analyzeText('Hello, World!')
>>> print(sentences[0][0].lemma)
hello
>>> print(sentences.conll())
# sent_id = 1
# text = Hello, World!
1       Hello   hello   INTJ    _       _               0       root      _ Len=5|Pos=1|SpaceAfter=No
2       ,       ,       PUNCT   _       _               1       punct     _ Len=1|Pos=6
3       World   World   PROPN   _       Number=Sing     1       vocative  _ Len=5|Pos=8|SpaceAfter=No
4       !       !       PUNCT   _       _               1       punct     _ Len=1|Pos=13
```

# Introducing LIMA, The Libre Multilingual Analyzer, a Natural Language Processing (NLP) toolkit

LIMA is a multilingual linguistic analyzer developed by the [CEA LIST](http://www-list.cea.fr/en), [LASTI laboratory](http://www.kalisteo.fr/en/index.htm) (French acronym for Text and Image Semantic Analysis Laboratory). LIMA is available under a dual licensing model, AGPL and commercial.

LIMA has [state of the art performance for more than 60 languages](https://github.com/aymara/lima-models/blob/master/eval.md) thanks to its recent deep learning (neural network) based modules. But it includes also a very powerful rules based mechanism called ModEx allowing to quickly extract information (entities, relations, events…) in new domains where annotated data does not exist.

The Free/Libre Open Source (FLOSS) version [available](https://github.com/aymara/lima) under the Affero General Public License (AGPL) is fully functional. You can thus use LIMA for any purpose as soon as any software linked to it or running it through Web services is Free software too.

The commercial version is completed with modules useful to some CEA LIST industrial partners. The commercial version is available directly from CEA LIST through R&D partnerships or through other partners with offers including support and adaptation to one's needs.

We welcome external contributions in the form of comments, suggestions, bug reports, bugs corrections, resources, etc. However, let note that before merging your contributions, we will ask you to sign a Copyright Assignment Agreement in order to allow the proper functioning of the dual licensing model.

## FEATURES
- easy to use simple GUI ;
- tokenization ;
- morphologic analysis including:
  - full-form dictionaries;
  - hyphen-words splitting;
  - concatenated words splitting (we're,...);
  - idiomatic expression recognizing;
  - part of speech tagging (deep-learning based with state of the art performance. Two other taggers are available for some languages: The LIMA legacy one, which is a little bit less performant but very useful for resources development, and a SVMTool++-based one [4]);
- Named Entities Recognition (standard rule-based and neural network-based):
- coreference resolution;
- parsing (neural network-based with state of the art performance and the old surface rule-based dependency parsing);
- semantic analysis (disambiguation and semantic role labeling);
- manual corpus annotation GUI;
- regression testing;
- evaluation tools.

## DOWNLOAD and INSTALLATION

We provide a Docker container. We also provide packages for several different GNU/Linux versions (as of 10/18/2021, Debian 11 and Ubuntu 20.04, but you must check what is available at the time of your download) and Microsoft Windows. There is finally instructions for building from the source code under GNU/Linux:

* [Docker container](Install-a-Docker-container)
* [Packages for various Linux distributions](Install-Linux-packages)
* [Packages for MS Windows 64](install-windows64-packages)
* [Building from source code](install-source-code)

LIMA is known to work under Max OS X, but there is currently no binary package available and no detailed build instructions. If you know how to build cmake/c++/qt/boost-based software under MacOS, you should be able to build it by yourself!

## DOCUMENTATION

* The [[LIMA User Manual]];
* Explanation on the [[Linguistic Processing Steps]] in LIMA;
* Explanation on [[Linguistic Processing Steps Not Included in the AGPL version of LIMA]].

## CREDITS
LIMA uses several open source libraries and linguistic resources. See the COPYING file for details.

## LICENCE
The Free/Libre Open Source (FLOSS) version of LIMA is available under the Affero General Public License (AGPL). A commercial version exists too.

## CONTACT
For any discussion, please use [the mailing list](https://groups.google.com/d/forum/aymara-lima). Or open a GitHub issue.

You can also contact directly [the LIMA maintainer](mailto:gael DOT de-chalendar AT cea DOT fr)

## REFERENCES

- [1] http://www-list.cea.fr/index.php/en
- [2] http://www.kalisteo.fr/en/index.htm
- [3] http://www.antinno.fr/
- [4] http://www.lsi.upc.edu/~nlp/SVMTool/


<script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create', 'UA-48448560-1', 'github.com');ga('send', 'pageview');</script>
