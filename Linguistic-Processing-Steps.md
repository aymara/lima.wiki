**DOCUMENT INITIALLY IN FRENCH. TRANSLATION ONGOING.**


Introduction
============

This page presents the different classical steps of language processing as handled by LIMA. For each step we will highlight processing mechanisms and resources used. We begin by examining the treatments used for the analysis of French , which will allow to understand the whole system. Then we look at the specific treatment of other languages, and finally we will draw up an inventory of linguistic resources.

We describe the data structures being manipulated while presenting processing modules.

French linguistic processing
============================

The analysis of a language consists of four major steps:

1. Tokenization: division of the text into tokens. Uses only characters.

2. Morphological analysis: assigning possible grammatical categories. Produce some local splittings (eg when handling idioms). Use only morphological information.

3. Part of Speech (PoS) Tagging and Parsing: extracts relevant grammatical category for each token and uses the categories to construct the syntactic dependencies. This analysis level uses the context of words.
     
4. Semantic Analysis: Disambiguation of word senses and semantic role labeling identifying the semantic role of the syntagms.

Each of these main steps is itself divided into basic steps. In addition, steps of producing analysis traces or intermediate results can be inserted between these analysis steps. All these steps are processing units or ProcessUnit. Together, they represent a sequence named ProcessUnit pipeline. A data structure called AnalysisContent is transmitted from a ProcessUnit to the next. It contains a set of analysis (AnalysisData) named data.

Each ProcessUnit is initialized with a \<group\> element from an XML configuration file.

Sections below provide a simplified view of the various ProcessUnit.

Tokenization
------------

Resources used : Characters table and splitting automaton (tokenizerAutomaton-fre.xml file)

Task description : The goal is to split the original text into tokens and connect them according to their sequence in the text. This step creates a graph containing a node for each token found and an arc between each pair of adjacent tokens. This graph is called an **analysis graph** ( AnalysisGraph ) to differentiate it from other graphs used in the remaining of the analysis. AnalysisGraph nodes are numbered from 0. In addition to the nodes corresponding to the tokens, the AnalysisGraph contains two "empty" nodes (with no attached information), nodes 0 and 1.

In French the tokenizer splits on spaces and dots, dealing intelligently dots indicating an abbreviation. (e.g. in F. Hollande, the dot after F is not an end of a sentence point). The tokenizer assigns to each token a tokenization status based on the characters it contains.

    ex: Il a vu 27 fois Titanic à l'U.G.C. de CLERMONT.

    token      statut
    ---------- ------------------
    Il         t\_capital\_1st
    a          t\_small
    vu         t\_small
    27         t\_integer
    fois       t\_small
    Titanic    t\_capital\_1st
    à          t\_small
    l'         t\_small
    U.G.C.     t\_acronym
    de         t\_small
    CLERMONT   t\_capital
    .          t\_sentence\_brk

  : Tokens of the example sentence and their tokenization status

![](resources/test1.tok.png)

SimpleWord: consulting the dictionary language 
-------------------------------------------------- - 

Resources used: Language dictionary, character table. 

Description: For each token, the language dictionary is interrogated in order to retrieve the list of possible grammatical categories and other morphological traits it is possible to assign to this token. If the token does not exist, the dictionary is queried with its unaccented and uncapitalized form. The dictionary has links to reaccentuated forms, which allows to find some orthographic corrections of the word. This is useful for example for fully capitalized words.

    > ex : "fois" gives the informations[^1] :
    >
    >     DictionaryEntry : form="fois"  final="false"
    >     - has linguistic infos :
    >     foundLingInfos : l="fois" n="fois"
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_GEN, NUMBER=L_SING,
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_GEN, NUMBER=L_PLUR,
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ATT_COD, NUMBER=L_SING,
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ATT_COD, NUMBER=L_PLUR,
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_U_MESURE, NUMBER=L_SING,
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_U_MESURE, NUMBER=L_PLUR,
    >     endLingInfos
    >     - has no concatenated infos
    >     - has no accented forms
    >
    > "légéreté" n'existe pas dans le dictionnaire. En revanche, sa
    > désaccentuation "legerete" va donner les informations suivantes :
    >
    >     DictionaryEntry : form="legerete"  final="false"
    >     - has no linguistic infos
    >     - has no concatenated infos
    >     - has accented forms :
    >     foundAccentedForm : form="légèreté"
    >     foundLingInfos : l="légèreté" n="légèreté"
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_GEN, NUMBER=L_SING,
    >     foundProperties : GENDER=L_FEM, MACRO=L_NC, MICRO=L_NC_ATT_COD, NUMBER=L_SING,
    >     endLingInfos
    >     endAccentedForm

The dictionary may also contain concatenated entries , such as "It's =\> It + is" in English. In this case , the token is replaced by two tokens , one for each component of the concatenated input.

Figure below shows a sample graph after access to the dictionary. For each node, you can see its number, its surface form (as it appears in the text ), its lemma (dictionary form) , the list of possible categories and the numerical values ​​of the token linguistic properties. These numerical values ​​are an integer coded representation  (compact and easy to handle) of all the morphological information of the token (category , time, gender, number, etc.) . A dedicated API allow to manipulate these codes to access the internal values ​​, the symbolic values, etc.

All tokens that were not found in the dictionary, neither in their surface form of their unaccentuated one remain unchanged, ie without linguistic information.

![](resources/test1.sw.png)


HyphenWord : cutting words with dashes
----------------------------------------

Resources used : Language dictionary, character table

Task Description : All words with a dash (ie with a '-') without any language information are splitted and each part is looked for in the dictionary. Attention, it is possible that a word with a dash exists in the dictionary, eg " plate-forme" (French). In this case it is handled in the previous step. Are handled here, onel words that do not have any linguistic information.

    > Eg " Israeli-Palestinian " does not exist in the dictionary. therefore
    > It will be split into " Israeli " and " Palestinian " that exist in the
    > dictionary .

The treatment also checks if the first word is not a known prefix. The prefixes are followed by a '-' in the dictionaries. For example , there is a "Franco-" entry in the French dictionary that attributes categories  different than those for "franco" (without '-' the word might be a reaccentuation to a proper noun while in a dash word it is impossible).

![](resources/test2.hyphen.png)

Recognition of idiomatic expressions
------------------------------------

Resources used: Idioms recognition rules

Task Description : Detect multiple tokens that constitute an idiomatic expression and assemble them into a single token.

    > Ex: Il a démarré sur les chapeaux de roues.
    >
    > "sur les chapeaux de roues" is an idiomatic expression, 5
    > tokens will therefore be replaced by only one with the category
    > Adverb.

The example below shows that the original nodes are preserved. We will see later that the link between the new node and those is stored in another graph, called annotation graph.

An idiom may be recognized on contiguous forms as in the previous example, but also on lemmas and for not contiguous expressions. This is the case of many expressions and also of reflexive verbs in French.

    > ex: Il s'est trompé.
    >
    > Here the reflexive verb " se tromper " is an
    > idiomatic expression

An idiomatic expression can be absolute or not. An absolute expression, when it is recognized , will be replaced by a token , whereas if it is not absolute , an alternative is added in the graph without deleting original nodes. 

    > Ex : Nous nous trompons, nous trompons nos maris, il n'y a pas de
    > raison.
    >
    > " nous trompons " is an idiomatic expression that recognizes a
    > reflexive verb . This expression is not absolute. In the first part of 
    > the example it is indeed the reflexive verb while it is not in the second one.

![](resources/test3.ie.png)

Handling of unknown words 
-------------------------

Resources Used: List of default categories (default-fre.txt) 

Task Description: This treatment involves assigning to each token remaining without any linguistic information default categories depending on its tokenization status. It is at this level that numbers in Arabic and Roman numerals are handled, but also acronyms and words that are not in the dictionary. Words beginning with a capital letter will be labeled  as proper names. The numbers may receive categories like numeral cardinal determiner, numeral cardinal pronoun, etc. 

The association between tokenization statuses and categories is done at the analysis dictionary source level.

Reconnaissance d'entités nommées
--------------------------------

Ressources utilisées:   Règles d'entitées nommées.

Description de la tâche:   La reconnaissance des entitées nommées consiste à identifier les dates, lieu, heures, expressions numériques, produits, évènements, organisations, présentes sur un ou plusieurs tokens, et à les remplacer par un seul token. Contrairement au traitement des expressions idiomatiques, le traitement des entitées nommées conserve les anciens tokens. Cette reconnaissance se base sur un ensemble de listes et de règles. On utilise des listes de lieu, de prénoms, l'organisation, etc. Les règles permettent d'utiliser cetains déclencheurs (comme "Monsieur ...", ou "la société ...". La syntaxe complète de ces règles est décrite dans le document [Spécifications du format des règles pour la construction d'automates de reconnaissance d'expressions](specif_regles.html). Il faut noter que le même moteur de règles est utilisé aussi bien pour la reconnaissance des expressions idiomatiques, l'analyse syntaxique en dépendances ou encore le peuplement d'ontologies.

Dans le cas de l'analyse du Français, le traitement des entitées nommées se trouve avant la désambiguisation, ce qui n'est pas le cas dans toutes les autres langues.

    > ex : Samedi 1er Avril, le président J. Chirac a reçu la visite du
    > chef d'état du Togo
    >
    > Les entités nommées présentes dans cette phrase sont :
    >
    > -   Samedi 1er Avril : DATE
    >
    > -   J. Chirac : PERSON
    >
    > -   Togo : LIEU
    >

Il faut aussi noter que on peut étendre la notion au-delà des pures entitées "nommées". On peut repérer de la meme manière les entités spécifiques à un domaine ; on parle alors d'Entités Spécifiques. Par exemple, dans le domaine aéronautique, on aura des types d'entités comme "compagnie aérienne", "constructeur aéronautique", "modèle d'avion", etc. Cette acception n'est pas généralement répandue dans le domaine. En cas de communication avec l'extérieur, il faut donc l'expliciter.

La description des entités nommées est l'occasion d'introduire une structure de données utilisée en divers endroits de l'analyse, le graphe d'annotation ou AnnotationGraph. Il s'agit d'un graphe dont les noeuds
et les arcs portent des annotations nommées, chaque annotation contenant un objet quelconque grâce à l'utilisation de la bibliothèque `boost`[^2] `boost::any`.

L'AnnotationGraph est un outil générique. Dans le cadre de LIMA, nous avons décidé d'insérer un noeud pour chaque noeud des graphes AnalysisGraph et PosGraph. Chacun de ces noeuds portent une annotation indiquant le graphe et le noeud auquel il correspond. Dans la figure ?, on voit que le noeud 24 correspond au noeud 7 du PosGraph.

La figure montre en haut un extrait de l'AnalysisGraph avant reconnaissance des entités nommées, en bas à droite le même graphe après et à gauche l'extrait de graphe d'annotation correspondant. On peut y
voir que les noeuds 2, 3 et 4 de l'AnalysisGraph ont été remplacés par le noeud 9. Cette information se retrouve dans l'annotation nommée SpecificEntity du graphe d'annotation, dans son attribut vertices. De
même, les noeuds du graphe d'annotation correspondant aux noeuds 2, 3 et 4 du graphe d'analyse (ici 2, 3 et 4 aussi) sont reliés par un arc annoté "belongstose" au noeud correspondant à celui de l'entité nommée.


Named entity recognition
--------------------------------

Resources used : Rules of entitées named .

Task Description : Recognition of Entities appointed is to identify the dates, location , times, numeric expressions , products, events, organizations, present on one or more tokens , and replacing them by a single token . Unlike the treatment of idioms , treatment of Entities named retains the old tokens. This recognition is based on a set of lists and rules. Lists of place names used in the organization , etc. . The rules allow the use cetains triggers (like " Sir ... " or "the company ..." . The full syntax of these rules is described in [ Format Specifications rules for the construction of automata recognition of expressions] ( specif_regles.html .) note that the same rules engine is used both for the recognition of idiomatic expressions, parsing addictions or the ontology population .

In the case of the analysis of the French , the treatment of Entities is named before the disambiguation, which is not the case in all other languages ​​.

    > Ex : Saturday 1st April , President J. Chirac has received a visit from
    > Chief of the Togo
    >
    > The named entities present in this sentence are :
    >
    > - Saturday 1st April: DATE
    >
    > - J. Chirac : PERSON
    >
    > - Togo : PLACE
    >

Also note that we can extend the concept beyond pure entitées " named " . Can be identified in the same manner entities specific to a domain and is referred to Specific Entities. For example, in aeronautics , there will be types of entities as " airline ", " aircraft manufacturer ", " model aircraft " , etc. . This meaning is not generally used in the field . If communication with the outside world , we must explicit.

The description of named entities is used to introduce a data structure used in various parts of the analysis, graph annotation or AnnotationGraph . This is a graph whose nodes
and arcs are named annotations , each annotation containing any object through the use of the library ` boost ` [^ 2 ] ` ` boost :: Any .

The AnnotationGraph is a generic tool . Under LIMA, we decided to insert a node for each node graphs and AnalysisGraph PosGraph . Each of these nodes are annotated to the graph and the node to which it corresponds. In the figure ? , It is seen that the node 24 is the node of PosGraph 7 .

The top figure shows an excerpt from the AnalysisGraph before named entity recognition , bottom right the same graph after and left to extract graph corresponding annotation. This can be
see that nodes 2 , 3 and 4 were replaced by AnalysisGraph node 9 . This information is found in the annotation named SpecificEntity graph annotation in its vertex attribute. of
Similarly, nodes of the graph corresponding to the annotation nodes 2 , 3 and 4 of the graph analysis ( here 2 , 3 and 4 as well) are connected by an arc annotated " belongstose " node corresponding to that of the entity named .


Désambiguisation (PoS Tagging)
------------------------------

Ressources utilisées: Matrices de désambiguisations : trigrammes et bigrammes

Description de la tâche: Cette tâche consiste à sélectionner la (ou les) catégorie(s) valide(s) parmis toutes les catégories grammaticales issues de l'analyse morphologique. Pour celà on utilise une matrice de trigrammes et de bigrammes, pondérés par leur fréquence. Ces matrices sont issues d'un texte annoté. Le programme permet de ne garder que les catégories possibles, voire uniquement la catégorie la plus probable.

    > ex: "La belle porte le voile."
    >
    >     1 | La | le#DET
    >     4 | belle | belle#NC
    >     10 | porte | porter#V
    >     16 | le | le#DET
    >     19 | voile | voile#NC
    >     24 | . | .#PONCTU_FORTE
    >
    > Cet exemple est intéressant car il est très ambigu. 'belle' peut
    > être ADJ ou NC, 'porte' peut être NC ou V, 'voile' peut être NC ou
    > V. L'ambiguité ne peut pas être levée entièrement par la syntaxe,
    > car il existe 2 interprétations possibles toutes deux valides
    > grammaticalement : une belle femme portant le voile, ou une belle
    > porte, en bois massif avec des sculptures qui voilerait
    > quelquechose. Cette interprétation est plus difficile mais la
    > structure de phrase est tout à fait correcte.
    >
    > Ici on a configuré le POS Tagger de façon à ce qu'il ne garde que
    > la possibilité la plus fréquente.
    >
    > Regardons maintenant : "La belle porte le retient." Ici retient ne
    > peut plus être NC mais seulement verbe.
    >
    >     1 | La | le#DET
    >     4 | belle | bel#ADJ
    >     10 | porte | porte#NC
    >     16 | le | le#PRON
    >     19 | retient | retenir#V
    >     26 | . | .#PONCTU_FORTE
    >
    > L'exemple montre que la tâche de désambiguisation est globale.
    > 'retient' ne peut plus être que Verbe, 'porte' devient donc NC et
    > 'belle' ADJ.

En cas d'erreur de désambiguïsation, un des premiers réflexes à avoir est de s'assurer que les bigrammes et trigrammes prévus sont bien présents dans la matrice de désambiguisation. Si ce n'est pas le cas, il faut enrichir le corpus d'apprentissage avec de nouvelles phrases contenant ces n-grammes. Cf. plus loin la section ?.

Du point de vue des structures de données manipulées, cette étape génère un nouveau graphe, du même format que l'AnalysisGraph mais dont chaque noeud a une et une seule microcatégorie. Notons que les noeuds peuvent malgré tout avoir plusieurs codes car cette étape ne désambiguise que la microcatégorie et non les autres attributs comme le genre, le temps ou le nombre. Le nouveau graphe s'appelle le PosGraph.

C'est à ce niveau que les nombres qui apparaissent sur les arcs des graphes prennent leur sens : il s'agit des trigrammes et bigrammes de micro-catégories (dans leur forme codée) qui ne sont pas présents dans les matrices. Ainsi, cette information peut permettre de comprendre pourquoi une interprétation est choisie plutôt qu'une autre et de compléter éventuellement le corpus d'apprentissage avec un morceau de texte permettant de compléter les matrices.

![](resources/test4.pos.png)

Reconnaissance des chaînes nominales et verbales
------------------------------------------------

Ressources utilisées: Matrice de chaînes nominales et verbales.

Description de la tâche: Il s'agit d'identifier les groupes nominaux et groupes verbaux. En fait, les groupes dont il s'agit ici vont au delà de l'acception habituelle puisque les chaînes relient tous les noeuds en relation plus ou moins lointaine avec un nom pour une chaîne nominale ou avec un verbe pour une chaîne verbale. Ces chaînes sont utilisés lors de la construction des mots composés pour éviter de construire des termes contenant des mots issus de chaînes différentes.

Les chaînes sont définies par un ensemble de catégories pouvant les débuter (la catégorie article défini est dans cet ensemble pour les chaînes nominales en français, par exemple), un ensemble de catégories pouvant les terminer (nom commun, par exemple) et un ensemble de transitions possible entre catégories (la transition article défini -\> nom commun est possible en français). L'algorithme utilisé est assez complexe puisqu'il doit trouver tous les chemins de chaînes possibles dans le graphe en évitant les chaînes trop courtes ou inclues les unes dans les autres.

Ce module est hérité des versions précédentes de l'analyseur. Il pourrait probablement être supprimé au prix d'un certain refactoring.

Analyse des dépendances syntaxiques
-----------------------------------

Ressources utilisées: Règles d'analyse syntaxique

Description de la tâche: L'analyse des dépendances syntaxiques s'appuie sur des règles qui permettent la reconnaissance des dépendances syntaxiques en fonctions des catégories grammaticales des termes. Ces règles sont encore une fois décrites à l'aide de la syntaxe décrite dans le document [Spécifications du format des règles pour la construction d'automates de reconnaissance d'expressions](specif_regles.html). On y utilise particulièrement le mécanisme d'expression de contraintes, pour vérifier des choses comme la non préexistance d'une relation de dépendance entre les noeuds concernés (pour éviter des bouclages infinis), les accords en nombre et en genre entre éléments, etc.

Les relations de dépendances sont stockées dans une structure de données dédiée (nommée DepGraph dans l'AnalysisData) qui est un graphe Boost contenant un noeud pour chaque noeud du graphe PosGraph et un arc pour chaque relation de dépendance trouvée. Les arcs ont pour unique propriété le nom de la relation de dépendance qu'ils portent.

>         @PrepComp:(@NomCommun|@Inc) (@AdverbePositifDansChaineNominale|@AdjPost|@DetNum|@PrepComp|@NomPropre){0-3} 
>            (@NomPropre)?:((@DetIndef)? @Determinant)? (@AdverbePositifDansChaineNominale|@AdjPren|@Prefixe){0-n} 
>            ((@Prenom){0-n} (de (la)?)?)? (@NomCommun|@NomPropre|@Inc|$L_ADJ-L_ADJ_QUALIFICATIF_EPITHETE_DETACHEE)
>           :COMPDUNOM:
>         +!GovernorOf(left.1,"SUBSUBJUX")
>         +SecondUngovernedBy(right.4,left.1,"ANY")
>         +SecondUngovernedBy(trigger.1,right.4,"ANY")
>         +CreateRelationBetween(right.4,left.1,"COMPDUNOM")
>         +CreateRelationBetween(trigger.1,right.4,"PREPSUB")
>         =>AddRelationInGraph()
>         =<ClearStoredRelations()

Le listing ci-dessus montre une règle utilisée pour repérer les compléments du nom, comme dans `chat vraiment bête de la très gentille voisine`. Dans ce cas, cette règle permettra de créer la relation COMPDUNOM de voisine vers chat comme on peut le voir sur la ?.

On remarquera l'utilisation de la contraine `!GovernorOf` qui vérifie que le nom qui sera la cible de la relation n'est pas source d'une relation entre noms juxtaposés (car dans ce cas c'est le nom cible de cette dernière qui doit être cible de la complémetation). On voit aussi l'utilisation de deux fois la contrainte `CreateRelationBetween`. Celle-ci crée la relation indiquée dès que les deux noeuds concernés sont trouvés durant la recherche et la stocke dans une structure temporaire. Si la règle est finalement validée, les relations stockées sont finalement ajoutées au graphe (action de succès `AddRelationInGraph`); sinon, elles sont oubliées (action d'échec `ClearStoredRelations`).

Les règles d'analyse syntaxique ne sont pas toutes dans un seul fichier de règles. En fait, elles ne sont même pas toutes dans un unique ProcessUnit (élément du pipeline). Les règles sont réparties en plusieurs ProcessUnit et plusieurs actions dans chacun d'eux pour des raisons de clarté ou parce que certaines dépendances doivent obligatoirement être trouvées avant d'autre pour servir de support à l'analyse.

![](resources/test6.sa.png)

Autres traitements linguistiques
================================

Desagglutination (allemand)
---------------------------
**Not available in the AGPL version of LIMA.**

Ressources utilisées:   
* *desagglutination categories* : liste des correspondances de catégories pour la désagglutination
* *desagglutination delimiters* : liste des délimiteurs possibles entres les agglutinations

Description de la tâche: Ce traitement consiste à chercher si un token est une agglutination de plusieurs tokens, éventuellement séparés par un délimiteur. Les tokens sont cherchés dans le dictionnaire de langue, les délimiteurs possibles sont spécifiés dans une ressource. Les mots agglutinés sont des mots pleins. Concrètement, le mot global prend les catégories possibles du dernier composant agglutiné. Ces catégories sont exploitées par le désambiguiseur, puis un second traitement (DesagglutionExpander) permet de séparer les composant afin d'extraire les parties.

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

[^1]: Tous les exemples d'accès au dictionnaire de langue sont réalisés à l'aide du programme `composedDict`, par exemple avec la commande "`composedDict --language=fre --dicoId=mainDictionary --key=fois`"

[^2]: boost est une collection de bibliothèques C++ développées dans l'optique d'être intégrées à une future version de la bibliothèque standards du C++. Les outils qu'elle contient comportent entre autres une bibliothèque de reconnaissance d'expressions régulières, une bibliothèque de gestion des dates et heures ou encore une bibliothèque de gestion de graphes. C'est d'ailleurs cette Boost Graph Library (BGL) qui est utilisée dans LIMA pour stocker tous les graphes manipulés.

[^3]: Un mot plein est un mot qui porte une information sémantique en lui-même. On classe en général comme mots pleins le noms, les verbes et les adjectifs. Par contraste, les mots vides sont ceux qui ne réfèrent pas directement un concept, comme les articles ou les prépositions, par exemple.