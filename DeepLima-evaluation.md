<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [LIMA 3.0 (aka DeepLIMA) performance](#lima-30-aka-deeplima-performance)
  - [Afrikaans](#afrikaans)
  - [Arabic](#arabic)
  - [Belarusian](#belarusian)
  - [Bulgarian](#bulgarian)
  - [Catalan](#catalan)
  - [Coptic](#coptic)
  - [Czech](#czech)
  - [Danish](#danish)
  - [German](#german)
  - [Greek](#greek)
  - [English](#english)
  - [Spanish](#spanish)
  - [Estonian](#estonian)
  - [Persian](#persian)
  - [French](#french)
  - [Galician](#galician)
  - [Hebrew](#hebrew)
  - [Hindi](#hindi)
  - [Serbian](#serbian)
  - [Armenian](#armenian)
  - [Indonesian](#indonesian)
  - [Japanese](#japanese)
  - [Korean](#korean)
  - [Latin](#latin)
  - [Lithuanian](#lithuanian)
  - [Latvian](#latvian)
  - [Dutch](#dutch)
  - [Norwegian Bokmål](#norwegian-bokm%C3%A5l)
  - [Norwegian Nynorsk](#norwegian-nynorsk)
  - [Polish](#polish)
  - [Portuguese](#portuguese)
  - [Romanian](#romanian)
  - [Russian](#russian)
  - [Slovenian](#slovenian)
  - [Serbian](#serbian-1)
  - [Swedish](#swedish)
  - [Ukrainian](#ukrainian)
  - [Uyghur](#uyghur)
  - [Vietnamese](#vietnamese)
  - [Chinese simplified](#chinese-simplified)
  - [Chinese](#chinese)
  - [Old Church Slavonic](#old-church-slavonic)
  - [Basque](#basque)
  - [Finnish](#finnish)
  - [Old French](#old-french)
  - [Irish](#irish)
  - [Hungarian](#hungarian)
  - [Italian](#italian)
  - [Kazakh](#kazakh)
  - [Kurmanji](#kurmanji)
  - [Classical Chinese](#classical-chinese)
  - [Marathi](#marathi)
  - [Maltese](#maltese)
  - [Old Russian](#old-russian)
  - [Slovak](#slovak)
  - [North Sami](#north-sami)
  - [Tamil](#tamil)
  - [Telugu](#telugu)
  - [Thai](#thai)
  - [Turkish](#turkish)
  - [Uyghur](#uyghur-1)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# LIMA 3.0 (aka DeepLIMA) performance

UDPipe values are from [[http://ufal.mff.cuni.cz/udpipe/models#universal_dependencies_25_models_performance]] (accessed on 20200210).

List of available languages :

[Afrikaans](#afrikaans)
[Arabic](#arabic)
[Belarusian](#belarusian)
[Bulgarian](#bulgarian)
[Catalan](#catalan)
[Coptic](#coptic)
[Czech](#czech)
[Danish](#danish)
[German](#german)
[Greek](#greek)
[English](#english)
[Spanish](#spanish)
[Estonian](#estonian)
[Persian](#persian)
[French](#french)
[Galician](#galician)
[Hebrew](#hebrew)
[Hindi](#hindi)
[Serbian](#serbian)
[Armenian](#armenian)
[Indonesian](#indonesian)
[Japanese](#japanese)
[Korean](#korean)
[Latin](#latin)
[Lithuanian](#lithuanian)
[Latvian](#latvian)
[Dutch](#dutch)
[Norwegian Bokmål](#norwegian-bokmål)
[Norwegian Nynorsk](#norwegian-nynorsk)
[Polish](#polish)
[Portuguese](#portuguese)
[Romanian](#romanian)
[Russian](#russian)
[Slovenian](#slovenian)
[Serbian](#serbian)
[Swedish](#swedish)
[Ukrainian](#ukrainian)
[Uyghur](#uyghur)
[Vietnamese](#vietnamese)
[Chinese simplified](#chinese-simplified)
[Chinese](#chinese)
[Old Church Slavonic](#old-church-slavonic)
[Basque](#basque)
[Finnish](#finnish)
[Old French](#old-french)
[Irish](#irish)
[Hungarian](#hungarian)
[Italian](#italian)
[Kazakh](#kazakh)
[Kurmanji](#kurmanji)
[Classical Chinese](#classical-chinese)
[Marathi](#marathi)
[Maltese](#maltese)
[Old Russian](#old-russian)
[Slovak](#slovak)
[North Sami](#north-sami)
[Tamil](#tamil)
[Telugu](#telugu)
[Thai](#thai)
[Turkish](#turkish)
[Uyghur](#uyghur)


## Afrikaans
- Dataset: af_afribooms
- udlang code: afr
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.91 |     99.60
Sentences  |   99.65 |     98.20
UPOS       |   96.78 |     95.00
UFeats     |   77.86 |     94.60
LAS        |   82.39 |     77.60
```

## Arabic
- Dataset: ar_padt
- udlang code: ara
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.89 |     94.60
Sentences  |   83.28 |     82.10
UPOS       |   75.90 |     90.40
UFeats     |   66.70 |     84.20
LAS        |   50.82 |     68.10
```

## Belarusian
- Dataset: be_hse
- udlang code: bel
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.71 |     99.80
Sentences  |   77.83 |     78.70
UPOS       |   93.50 |     84.30
UFeats     |   64.18 |     65.30
LAS        |   57.17 |     52.90
```

## Bulgarian
- Dataset: bg_btb
- udlang code: bul
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.80 |     99.90
Sentences  |   92.55 |     94.20
UPOS       |   98.73 |     97.60
UFeats     |   90.80 |     95.40
LAS        |   87.24 |     85.10
```

## Catalan
- Dataset: ca_ancora
- udlang code: cat
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.92 |    100.00
Sentences  |   99.35 |     99.40
UPOS       |   98.34 |     98.10
UFeats     |   92.93 |     97.70
LAS        |   88.19 |     85.90
```

## Coptic
- Dataset: cop_scriptorium
- udlang code: cop
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.40 |     70.70
Sentences  |   20.85 |     27.70
UPOS       |   20.63 |     67.10
UFeats     |   19.59 |     50.20
LAS        |    1.40 |     41.80
```

## Czech
- Dataset: cs_pdt
- udlang code: ces
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.85 |     99.90
Sentences  |   93.22 |     93.30
UPOS       |   98.75 |     98.20
UFeats     |   36.23 |     92.40
LAS        |   89.17 |     84.00
```

## Danish
- Dataset: da_ddt
- udlang code: dan
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.78 |     99.80
Sentences  |   89.78 |     89.80
UPOS       |   96.82 |     95.40
UFeats     |   92.72 |     94.80
LAS        |   79.72 |     76.00
```

## German
- Dataset: de_hdt
- udlang code: deu
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.95 |     99.90
Sentences  |   95.30 |     92.60
UPOS       |   90.45 |     97.80
UFeats     |   32.77 |     91.40
LAS        |   81.06 |     92.30
```

## Greek
- Dataset: el_gdt
- udlang code: ell
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.81 |     99.90
Sentences  |   90.21 |     90.20
UPOS       |   93.76 |     95.70
UFeats     |   84.42 |     90.30
LAS        |   81.13 |     83.00
```

## English
- Dataset: en_ewt
- udlang code: eng
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   98.81 |     98.90
Sentences  |   77.72 |     77.40
UPOS       |   94.88 |     93.30
UFeats     |   90.86 |     94.20
LAS        |   80.72 |     77.00
```

## Spanish
- Dataset: es_ancora
- udlang code: spa
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.91 |    100.00
Sentences  |   97.97 |     98.30
UPOS       |   93.37 |     98.30
UFeats     |   87.28 |     98.10
LAS        |   70.70 |     85.10
```

## Estonian
- Dataset: et_edt
- udlang code: est
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.88 |    100.00
Sentences  |   89.32 |     91.60
UPOS       |   96.99 |     95.60
UFeats     |   90.05 |     93.40
LAS        |   81.96 |     75.80
```

## Persian
- Dataset: fa_seraji
- udlang code: fas
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.91 |     99.70
Sentences  |   99.25 |     98.80
UPOS       |   96.63 |     96.00
UFeats     |   86.92 |     96.10
LAS        |   83.12 |     79.60
```

## French
- Dataset: fr_sequoia
- udlang code: fra
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.61 |     99.10
Sentences  |   83.81 |     87.50
UPOS       |   96.04 |     96.10
UFeats     |   89.35 |     95.00
LAS        |   82.37 |     82.10
```

## Galician
- Dataset: gl_ctg
- udlang code: gla
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.80 |     99.20
Sentences  |   95.58 |     97.20
UPOS       |   92.79 |     96.30
UFeats     |   96.13 |     99.00
LAS        |   72.38 |     76.20
```

## Hebrew
- Dataset: he_htb
- udlang code: heb
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.85 |     85.00
Sentences  |  100.00 |     99.40
UPOS       |   54.87 |     80.50
UFeats     |   42.32 |     78.70
LAS        |   31.43 |     58.30
```

## Hindi
- Dataset: hi_hdtb
- udlang code: hin
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.92 |    100.00
Sentences  |   99.08 |     98.90
UPOS       |   97.26 |     95.90
UFeats     |   84.10 |     90.40
LAS        |   90.12 |     87.20
```

## Serbian
- Dataset: hr_set
- udlang code: srp
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.86 |
Sentences  |   94.15 |
UPOS       |   97.66 |
UFeats     |   81.44 |
LAS        |   82.03 |
```

## Armenian
- Dataset: hy_armtdp
- udlang code: hye
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.76 |     99.30
Sentences  |   96.61 |     97.80
UPOS       |   92.73 |     92.00
UFeats     |   70.73 |     84.70
LAS        |   70.42 |     68.50
```

## Indonesian
- Dataset: id_gsd
- udlang code: ind
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.95 |    100.00
Sentences  |   93.13 |     94.10
UPOS       |   93.26 |     93.00
UFeats     |   89.68 |     93.90
LAS        |   75.36 |     74.60
```

## Japanese
- Dataset: ja_gsd
- udlang code: jpn
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   90.49 |     90.60
Sentences  |   94.11 |     94.70
UPOS       |   88.44 |     88.00
UFeats     |   88.92 |     90.60
LAS        |   74.56 |     73.70
```

## Korean
- Dataset: ko_kaist
- udlang code: kor
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.90 |    100.00
Sentences  |  100.00 |    100.00
UPOS       |   94.12 |     93.30
UFeats     |   99.90 |      0.00
LAS        |   83.85 |     70.60
```

## Latin
- Dataset: la_proiel
- udlang code: lat
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.98 |     99.90
Sentences  |   37.74 |     36.80
UPOS       |   95.12 |     94.50
UFeats     |   82.31 |     86.70
LAS        |   65.73 |     60.10
```

## Lithuanian
- Dataset: lt_alksnis
- udlang code: lit
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.59 |     99.90
Sentences  |   87.70 |     87.90
UPOS       |   94.93 |     90.40
UFeats     |   74.17 |     82.30
LAS        |   72.61 |     62.50
```

## Latvian
- Dataset: lv_lvtb
- udlang code: lat
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.35 |     99.30
Sentences  |   98.01 |     98.70
UPOS       |   95.90 |     93.50
UFeats     |   73.21 |     89.50
LAS        |   82.47 |     74.20
```

## Dutch
- Dataset: nl_lassysmall
- udlang code: nld
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.60 |     99.80
Sentences  |   73.80 |     75.40
UPOS       |   94.98 |     94.10
UFeats     |   92.61 |     93.70
LAS        |   78.35 |     75.00
```

## Norwegian Bokmål
- Dataset: no_bokmaal
- udlang code: nob
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.96 |    100.00
Sentences  |   97.55 |     96.50
UPOS       |   98.07 |     96.60
UFeats     |   87.65 |     95.40
LAS        |   88.55 |     84.40
```

## Norwegian Nynorsk
- Dataset: no_nynorsk
- udlang code: nno
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.85 |     99.90
Sentences  |   93.68 |     94.10
UPOS       |   10.20 |     96.00
UFeats     |   38.79 |     94.90
LAS        |    2.80 |     82.80
```

## Polish
- Dataset: pl_pdb
- udlang code: pol
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.74 |     99.80
Sentences  |   96.37 |     97.30
UPOS       |   97.27 |     97.10
UFeats     |   84.78 |     88.60
LAS        |   85.48 |     82.70
```

## Portuguese
- Dataset: pt_gsd
- udlang code: por
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.88 |     99.80
Sentences  |   96.50 |     97.10
UPOS       |   95.47 |     97.00
UFeats     |   94.33 |     99.70
LAS        |   85.32 |     85.90
```

## Romanian
- Dataset: ro_nonstandard
- udlang code: ron
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   98.83 |     98.20
Sentences  |   96.92 |     96.70
UPOS       |   95.42 |     94.20
UFeats     |   49.63 |     88.40
LAS        |   81.09 |     77.10
```

## Russian
- Dataset: ru_syntagrus
- udlang code: rus
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.53 |     99.60
Sentences  |   98.59 |     98.80
UPOS       |   98.34 |     97.80
UFeats     |   96.09 |     93.50
LAS        |   90.19 |     85.00
```

## Slovenian
- Dataset: sl_ssj
- udlang code: slv
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   98.38 |     98.00
Sentences  |   66.24 |     68.00
UPOS       |   96.60 |     94.20
UFeats     |   77.52 |     86.50
LAS        |   81.94 |     76.40
```

## Serbian
- Dataset: sr_set
- udlang code: srp
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.91 |    100.00
Sentences  |   94.24 |     93.00
UPOS       |   97.96 |     97.10
UFeats     |   80.36 |     91.10
LAS        |   85.51 |     81.80
```

## Swedish
- Dataset: sv_talbanken
- udlang code: swe
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.78 |     99.90
Sentences  |   95.39 |     96.10
UPOS       |   97.25 |     95.60
UFeats     |   92.01 |     94.50
LAS        |   82.15 |     78.60
```

## Ukrainian
- Dataset: uk_iu
- udlang code: ukr
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.49 |     99.80
Sentences  |   93.06 |     96.60
UPOS       |   96.86 |     94.90
UFeats     |   82.06 |     84.30
LAS        |   81.26 |     74.80
```

## Uyghur
- Dataset: ur_udtb
- udlang code: uig
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.93 |    100.00
Sentences  |   98.60 |     98.30
UPOS       |   93.23 |     92.40
UFeats     |   75.08 |     80.80
LAS        |   78.46 |     76.90
```

## Vietnamese
- Dataset: vi_vtb
- udlang code: vie
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   84.48 |     85.40
Sentences  |   91.78 |     93.50
UPOS       |   73.53 |     76.40
UFeats     |   80.27 |     85.00
LAS        |   39.90 |     40.60
```

## Chinese simplified
- Dataset: zh_gsdsimp
- udlang code: zho-simp
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   92.07 |     90.30
Sentences  |   97.01 |     99.10
UPOS       |   88.09 |     84.20
UFeats     |   86.47 |     89.00
LAS        |   67.67 |     58.70
```

## Chinese
- Dataset: zh_gsd
- udlang code: zho
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   91.42 |     90.30
Sentences  |   97.39 |     99.10
UPOS       |   87.53 |     84.10
UFeats     |   85.85 |     89.00
LAS        |   67.66 |     57.80
```

## Old Church Slavonic
- Dataset: cu_proiel
- udlang code: slv
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.97 |    100.00
Sentences  |   37.85 |     41.40
UPOS       |   94.40 |     93.50
UFeats     |   76.87 |     86.80
LAS        |   67.91 |     65.30
```

## Basque
- Dataset: eu_bdt
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.92 |     99.90
Sentences  |   99.67 |     99.80
UPOS       |   95.12 |     92.30
UFeats     |   83.16 |     87.30
LAS        |   77.89 |     69.90
```

## Finnish
- Dataset: fi_tdt
- udlang code: fin
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.62 |     99.70
Sentences  |   89.45 |     88.60
UPOS       |   96.77 |     94.30
UFeats     |   91.25 |     92.00
LAS        |   84.92 |     76.80
```

## Old French
- Dataset: fro_srcmf
- udlang code: fro
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.98 |     99.90
Sentences  |   75.67 |    100.00
UPOS       |   94.52 |     94.20
UFeats     |   87.27 |     96.00
LAS        |   81.43 |     79.30
```

## Irish
- Dataset: ga_idt
- udlang code: gle
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.58 |     99.70
Sentences  |   96.94 |     97.50
UPOS       |   89.48 |     90.00
UFeats     |   58.61 |     77.70
LAS        |   63.38 |     66.40
```

## Hungarian
- Dataset: hu_szeged
- udlang code: hun
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.79 |     99.80
Sentences  |   95.49 |     95.90
UPOS       |   94.10 |     90.60
UFeats     |   85.31 |     88.10
LAS        |   71.82 |     67.20
```

## Italian
- Dataset: it_isdt
- udlang code: ita
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.83 |     99.80
Sentences  |   98.76 |     98.80
UPOS       |   96.78 |     97.20
UFeats     |   93.77 |     97.10
LAS        |   86.68 |     86.20
```

## Kazakh
- Dataset: kk_ktb
- udlang code: kaz
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   93.28 |
Sentences  |   81.35 |
UPOS       |   53.46 |
UFeats     |   39.88 |
LAS        |   22.31 |
```

## Kurmanji
- Dataset: kmr_mg
- udlang code: kmr
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   95.18 |
Sentences  |   90.28 |
UPOS       |   51.70 |
UFeats     |   32.12 |
LAS        |   22.12 |
```

## Classical Chinese
- Dataset: lzh_kyoto
- udlang code: lzh
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.22 |     99.50
Sentences  |   41.25 |     41.70
UPOS       |   89.13 |     89.90
UFeats     |   77.90 |     92.30
LAS        |   62.14 |     62.90
```

## Marathi
- Dataset: mr_ufal
- udlang code: mar
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   96.77 |     90.20
Sentences  |   86.36 |     92.60
UPOS       |   65.82 |     71.50
UFeats     |   43.96 |     60.80
LAS        |   33.80 |     49.50
```

## Maltese
- Dataset: mt_mudt
- udlang code: mlt
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.75 |     99.80
Sentences  |   82.19 |     86.30
UPOS       |   90.85 |     93.80
UFeats     |   99.75 |      0.00
LAS        |   65.42 |     71.80
```

## Old Russian
- Dataset: orv_torot
- udlang code: orv
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.95 |    100.00
Sentences  |   25.91 |     29.60
UPOS       |   90.61 |     89.90
UFeats     |   71.33 |     81.80
LAS        |   58.71 |     56.90
```

## Slovak
- Dataset: sk_snk
- udlang code: slv
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.80 |    100.00
Sentences  |   84.60 |     85.30
UPOS       |   95.51 |     92.90
UFeats     |   71.96 |     80.30
LAS        |   83.21 |     76.30
```

## North Sami
- Dataset: sme_giella
- udlang code: sme
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.59 |     99.90
Sentences  |   99.65 |     98.80
UPOS       |   86.35 |     87.80
UFeats     |   75.99 |     82.50
LAS        |   59.48 |     57.90
```

## Tamil
- Dataset: ta_ttb
- udlang code: tam
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.49 |     94.50
Sentences  |   96.30 |     97.50
UPOS       |   73.54 |     81.30
UFeats     |   46.52 |     80.50
LAS        |   40.71 |     52.00
```

## Telugu
- Dataset: te_mtg
- udlang code: tel
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |  100.00 |     99.60
Sentences  |   97.95 |     96.60
UPOS       |   90.85 |     90.30
UFeats     |   98.34 |     98.50
LAS        |   77.25 |     75.80
```

## Thai
- Dataset: th_pud
- udlang code: tha
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   91.31 |
Sentences  |   61.68 |
UPOS       |   83.30 |
UFeats     |   86.27 |
LAS        |   67.19 |
```

## Turkish
- Dataset: tr_imst
- udlang code: tur
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.79 |     98.30
Sentences  |   96.23 |     97.00
UPOS       |   90.16 |     91.60
UFeats     |   65.06 |     88.50
LAS        |   54.43 |     55.10
```

## Uyghur
- Dataset: ug_udt
- udlang code: uig
```
Metric     | LIMA F1 | UDPipe F1
-----------+---------+----------
Tokens     |   99.64 |     99.50
Sentences  |   81.90 |     81.90
UPOS       |   85.58 |     87.70
UFeats     |   72.98 |     84.00
LAS        |   54.26 |     56.70
```
