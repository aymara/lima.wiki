**DOCUMENT INITIALLY IN FRENCH. TRANSLATION ONGOING.**

Linguistic processing modules not included in the AGPL version of LIMA
======================================================================

Desagglutination (allemand)
---------------------------
**Not available in the AGPL version of LIMA.**

Ressources utilisées:   
* *desagglutination categories* : liste des correspondances de catégories pour la désagglutination
* *desagglutination delimiters* : liste des délimiteurs possibles entres les agglutinations

Description de la tâche: Ce traitement consiste à chercher si un token est une agglutination de plusieurs tokens, éventuellement séparés par un délimiteur. Les tokens sont cherchés dans le dictionnaire de langue, les délimiteurs possibles sont spécifiés dans une ressource. Les mots agglutinés sont des mots pleins [[3](#note3)]. Concrètement, le mot global prend les catégories possibles du dernier composant agglutiné. Ces catégories sont exploitées par le désambiguiseur, puis un second traitement (DesagglutionExpander) permet de séparer les composant afin d'extraire les parties.

> ex : Vorlesungsbetrieb =\> Vorlesung + (s) + betrieb
>
> 'Vorlesung' et 'betrieb' sont 2 mots pleins du dictionnaire. 'betrieb'
> peut être V ou NC, le mot agglutiné prend les catégories possible du
> dernier composant, donc V ou NC.

HyperwordStemmer (arabe)
------------------------
**Not available in the AGPL version of LIMA.**

Ressources utilisées: Dictionnaires de proclitiques, d'enclitiques et de radicaux (dictionnaire de langue).

Description de la tâche: Ce traitement est utilisé pour décomposer les mots formés avec un proclitique, un enclitique et un radical. Les proclitiques et enclitiques sont extraits de dictionnaires spécifiques.

ChineseSegmenter (chinois)
--------------------------
**Not available in the AGPL version of LIMA.**

Ressources utilisées: Dictionnaire de langue

Description de la tâche: Ce traitement est utilisé pour proposer des découpages des phrases en chinois. Le principe est de découper la phrase au fur et à mesure avec des mots trouvés dans le dictionnaire. On ne retient que les découpages contenant un nombre minimal de mots, avec une tolérance paramétrable (par exemple pour une tolérance de 1 si le chemin minimal contient 5 mots, on retient les chemins de longueur 5 et 6). Les segmentations extraites sont ensuite filtrées par la désambiguïsation. Une variante est utilisée pour le japonais.

Les Ressources
==============

Table de caractères et automate de découpage
--------------------------------------------

Il s'agit du fichier 'tokenizerAutomaton-fre.xml'. Ce fichier contient la table des caractères de la langue en UTF8, et pour chaque caractère sa désaccentuation.

On y trouve également la définition de l'automate de découpage, au format XML. Sa structure est assez complexe. Un refactoring est prévu.

Dictionnaire de langue
----------------------

Le dictionnaire de langue contient pour chaque mot de la langue, l'ensemble des informations linguistiques possible pour ce mot. Les informations linguistiques peuvent être :

-   lemme, forme normalisée, propriétés linguistiques (genre, nombre, catégories grammaticales)

        Interrogation du dictionnaire pour le mot : "cours" :

        foundLingInfos : l="cour" n="cour"
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_GEN, NUMBER=L_PLUR,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ATT_COD, NUMBER=L_PLUR,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ANNONCEUR_SOCIETE, NUMBER=L_PLUR,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ANNONCEUR_NOM, NUMBER=L_PLUR,
        endLingInfos
        foundLingInfos : l="courir" n="courir"
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_2, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_INTRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_2, SYNTAX=L_INTRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_IMPERATIF, NUMBER=L_SING, PERSON=L_2, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_IMPERATIF, NUMBER=L_SING, PERSON=L_2, SYNTAX=L_INTRANS, TIME=L_PRES,
        endLingInfos
        foundLingInfos : l="cours" n="cours"
        foundProperties : GENDER=L_MASC, MACRO=L_NC, MICRO=L_NC_GEN, NUMBER=L_SING,
        foundProperties : GENDER=L_MASC, MACRO=L_NC, MICRO=L_NC_GEN, NUMBER=L_PLUR,
        foundProperties : GENDER=L_MASC, MACRO=L_NC, MICRO=L_NC_ATT_COD, NUMBER=L_SING,
        foundProperties : GENDER=L_MASC, MACRO=L_NC, MICRO=L_NC_ATT_COD, NUMBER=L_PLUR,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ANNONCEUR_LIEU, NUMBER=L_SING,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ANNONCEUR_SOCIETE, NUMBER=L_SING,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ANNONCEUR_SOCIETE, NUMBER=L_PLUR,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ANNONCEUR_NOM, NUMBER=L_SING,
        foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ANNONCEUR_NOM, NUMBER=L_PLUR,
        endLingInfos

-   forme concaténée, dans ce cas chaque composant est décrit

        foundConcatenated
        foundComponent : form="it" pos="0" len="2"
        foundLingInfos : l="it" n="it"
        foundProperties : MACRO=L_PRON, MICRO=L_PRONOM_PERSONNEL_IT,
        endLingInfos
        endComponent
        foundComponent : form="'s" pos="2" len="2"
        foundLingInfos : l="be" n="be"
        foundProperties : MACRO=L_V, MICRO=L_IS,
        endLingInfos
        foundLingInfos : l="have" n="have"
        foundProperties : MACRO=L_V, MICRO=L_HAS,
        endLingInfos
        endComponent
        endConcatenated

-   lien vers une forme réaccentuée du mot.

        foundAccentedForm : form="évite"
        foundLingInfos : l="éviter" n="éviter"
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_3, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_INTRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_3, SYNTAX=L_INTRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_PRONOMINAL, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_INDICATIF, NUMBER=L_SING, PERSON=L_3, SYNTAX=L_PRONOMINAL, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_SUBJONCTIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_SUBJONCTIF, NUMBER=L_SING, PERSON=L_3, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_SUBJONCTIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_INTRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_SUBJONCTIF, NUMBER=L_SING, PERSON=L_3, SYNTAX=L_INTRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_SUBJONCTIF, NUMBER=L_SING, PERSON=L_1, SYNTAX=L_PRONOMINAL, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_SUBJONCTIF, NUMBER=L_SING, PERSON=L_3, SYNTAX=L_PRONOMINAL, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_IMPERATIF, NUMBER=L_SING, PERSON=L_2, SYNTAX=L_TRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_IMPERATIF, NUMBER=L_SING, PERSON=L_2, SYNTAX=L_INTRANS, TIME=L_PRES,
        foundProperties : MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_IMPERATIF, NUMBER=L_SING, PERSON=L_2, SYNTAX=L_PRONOMINAL, TIME=L_PRES,
        endLingInfos
        endAccentedForm
        foundAccentedForm : form="évité"
        foundLingInfos : l="éviter" n="éviter"
        foundProperties : GENDER=L_MASC, MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_PARTICIPE_PASSE, NUMBER=L_SING, SYNTAX=L_TRANS, TIME=L_PASS,
        foundProperties : GENDER=L_MASC, MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_PARTICIPE_PASSE, NUMBER=L_SING, SYNTAX=L_INTRANS, TIME=L_PASS,
        foundProperties : GENDER=L_MASC, MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_PARTICIPE_PASSE, NUMBER=L_SING, SYNTAX=L_PRONOMINAL, TIME=L_PASS,
        foundProperties : GENDER=L_MASC, MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_PARTICIPE_ATTRIBUT, NUMBER=L_SING, SYNTAX=L_TRANS, TIME=L_PASS,
        foundProperties : GENDER=L_MASC, MACRO=L_V, MICRO=L_VERBE_PRINCIPAL_PARTICIPE_ATTRIBUT, NUMBER=L_SING, SYNTAX=L_PRONOMINAL, TIME=L_PASS,
        endLingInfos
        foundLingInfos : l="évité" n="évité"
        foundProperties : GENDER=L_MASC, MACRO=L_ADJ, MICRO=L_ADJ_QUALIFICATIF_EPITHETE_POSTN, NUMBER=L_SING,
        foundProperties : GENDER=L_MASC, MACRO=L_ADJ, MICRO=L_ADJ_QUALIFICATIF_EPITHETE_DETACHEE, NUMBER=L_SING,
        foundProperties : GENDER=L_MASC, MACRO=L_ADJ, MICRO=L_ADJ_QUALIFICATIF_ATT_DU_S, NUMBER=L_SING,
        foundProperties : GENDER=L_MASC, MACRO=L_ADJ, MICRO=L_ADJ_QUALIFICATIF_ATT_DU_COD, NUMBER=L_SING,
        endLingInfos
        endAccentedForm

Le dictionnaire binaire utilisé pendant l'analyse est généré à partir d'une liste de mots simples qui sont fléchis de façon à produire l'ensemble des formes possibles de la langue. Cette liste de forme est ensuite enrichie de diverses informations puis compilée. L'ensemble de cette procédure fera l'objet d'un document séparé, encore à écrire...

Expressions idiomatiques
------------------------

Les expressions idiomatiques sont des automates, au même titre que les règles de reconnaissance des entitées nommées et de l'analyse syntaxique ci-après. Seulement, nous disposons d'un format d'entrée simplifié :

    D;;A;Porto;Porto Rico;nom propre féminin;
    D;;A;[S]&Ministre;[J]Premier [S]&Ministre;nom masculin;Premier Ministre
    D;;;beau;[V]&avoir (D) beau faire;verbe intransitif;avoir beau faire

Dans ce format, on trouve plusieurs champs séparés par des ';'.
-   1er champ : un identifiant indiquant la provenance ;
-   2ème champ : non utilisé ;
-   3ème champ : A indique une expression idiomatique absolue ;
-   4ème champ : le déclencheur : token de l'expression déclencheur de la règle ;
-   5ème champ : l'expression idiomatique ;
-   6ème champ : la catégorie grammaticale ;
-   7ème champ : la normalisation.

Matrices de désambiguisation
----------------------------

Les matrices de désambiguisation sont un ensemble de trigrammes (ou de bigrammes) accompagnés de leur fréquence. Un trigramme est une succession possible de 3 catégories grammaticales. Pour construire ces
ressources linguistiques nous utilisont des corpus annotés et désambiguisés, c'est à dire où pour chaque token on précise la bonne catégorie grammaticale.

Exemple : extrait de corpus annoté

    le      Dad
    plan    Ncg
    de      Ss
    fermeture       Ncg
    de      Sg
    l'      Dad
    usine   Ncg

De ce texte annoté sont extraits les successions de catégories, qui seront ensuite regroupées et comptabilisés dans les matrices de trigrammes et bigrammes. La correspondance entre les noms de catégories
utilisés dans ces corpus et les noms de catégories internes sont indiquées dans un fichier nommé `code_symbolic2lic2m.txt` présent dans le même répertoire que le fichier du corpus.

Règles pour entités nommées et dépendances syntaxiques
------------------------------------------------------

La reconnaissance des entitées nommées et des dépendances syntaxiques s'appuie sur des règles d'automates. Dans le cas des entitées nommées, les règles sont construites à partir de listes de mots (prénoms, villes,
pays ...) ainsi que de règle de structures utilisant éventuellement des déclencheurs (Monsieur, société, ...). Les règles concernant les dépendances syntaxiques sont essentielles basées sur la structure syntaxique de la phrase et s'appuient sur les catégories grammaticales reconnues par le système. La syntaxe des règles est décrite ici: [Spécifications du format des règles pour la construction d'automates de
reconnaissance d'expressions](specif_regles.html).

Le programme pour compiler un fichier de règles est compile-rules. Il s'utilise ainsi :

compile-rules --language=\<lang\> --output=\<binary output file\> \<rules input file\>

<a name="note1">[1]</a>: Tous les exemples d'accès au dictionnaire de langue sont réalisés à l'aide du programme `composedDict`, par exemple avec la commande "`composedDict --language=fre --dicoId=mainDictionary --key=fois`"

<a name="note2">[2]</a>: boost est une collection de bibliothèques C++ développées dans l'optique d'être intégrées à une future version de la bibliothèque standards du C++. Les outils qu'elle contient comportent entre autres une bibliothèque de reconnaissance d'expressions régulières, une bibliothèque de gestion des dates et heures ou encore une bibliothèque de gestion de graphes. C'est d'ailleurs cette Boost Graph Library (BGL) qui est utilisée dans LIMA pour stocker tous les graphes manipulés.

<a name="note3">[3]</a>: Un mot plein est un mot qui porte une information sémantique en lui-même. On classe en général comme mots pleins le noms, les verbes et les adjectifs. Par contraste, les mots vides sont ceux qui ne réfèrent pas directement un concept, comme les articles ou les prépositions, par exemple.