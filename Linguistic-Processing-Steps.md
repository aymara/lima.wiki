Introduction
============

LIMA signifie LIc2m Multilingual Analyzer. C'est donc --- faut-il
l'expliciter ? --- l'analyseur linguistique multilingue du CEA-LIST
LIC2M. Attention, LIMA n'est pas le moteur de recherche du laboratoire.
Celui-ci, pour des raisons historiques porte actuellement le superbe nom
de S2. Ce devrait un jour être modifié. Les modules logiciels qui
composent LIMA sont appelés s2common et s2lp car il s'agissait
initialement des modules commun et d'analyse linguistique (linguistic
processing, d'où lp dans s2lp) du moteur de recherche. Ces deux modules
sont maintenant largement indépendants du moteur (qui continue à les
utiliser) mais ont conservé leurs dénominations malgré tout.

Ce document présente les différentes étapes du traitement linguistique.
Pour chaque étape on essaira de mettre en évidence les mécanismes de
traitement ainsi que les ressources utilisées. Nous commencerons par
examiner les traitements utilisés pour l'analyse du Français, ce qui
permettra d'appréhender le système dans son ensemble. Ensuite, nous
étudierons les traitements spécifiques à d'autres langues, et enfin nous
dresserons un inventaire des ressources linguistiques.

Nous décrirons au fur et à mesure les structures de données manipulées.

Traitement linguistique du Français
===================================

L'analyse d'une langue est composée de 3 grandes étapes :

1.  Tokenization : découpage du texte en tokens, utilise uniquement les
    caractères.

2.  Analyse Morphologique : assignation des catégories grammaticales
    possibles, quelques redécoupages locaux (par exemple lors du
    traitement des expressions idiomatiques), utilise uniquement les
    informations morphologiques

3.  Part of Speech (PoS) Tagging et Analyse syntaxique : extrait la
    catégorie grammaticale pertinente pour chaque token et utilise ces
    catégories pour construire les dépendances syntaxiques. Ce niveau
    d'analyse utilise le contexte des mots.

Chacune de ces grandes étapes est elle-même découpée en étapes
élémentaires. De plus, des étapes de production de traces de l'analyse
ou de résultats intermédiaires peuvent être insérées entre ces étapes
d'analyse. Toutes ces étapes sont des unités de traitement ou
ProcessUnit. Ensembles, ces ProcessUnit représentent une séquence nommée
pipeline. Une structure de données nommée AnalysisContent est transmise
de ProcessUnit en ProcessUnit. Elle contient un ensemble de données
d'analyse (AnalysisData) nommées.

Chaque ProcessUnit est initialisé à l'aide d'un élément \<group\> issu
d'un fichier de configuration XML.

Les sections ci-dessous présentent une vue simplifiée des différents
ProcessUnit.

Tokenization
------------

Ressources utilisées
:   Table de caractères et automate de découpage (fichier
    tokenizerAutomaton-fre.xml)

Description de la tâche
:   Il s'agit de découper le texte initial en tokens et de les relier
    entre eux selon leur enchaînement dans le texte. Cette étape crée un
    graphe contenant un noeud pour chaque token trouvé et un arc entre
    chaque paire de tokens adjacents. Ce graphe est appelé *graphe
    d'analyse* (`AnalysisGraph`) pour le différencier d'autres graphes
    utilisés dans la suite de l'analyse. Les noeuds de l'AnalysisGraph
    sont numérotés à partir de 0. En plus des noeuds correspondant aux
    tokens, l'AnalysisGraph comprend deux noeuds "vides" (sans aucune
    information attachée), les noeuds 0 et 1.

    En français le tokenizer découpe selon les espaces et les points, en
    traitant de manière intelligente les points qui signalent une
    abbréviation. (ex. : dans *C. Fluhr*, le point après C n'est pas un
    point de fin de phrase). Le tokenizer assigne à chaque token un
    *statut de tokenization* en fonction des caractères qu'il contient.

    > ex: Il a vu 27 fois Titanic à l'U.G.C. de CLERMONT.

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

  : Les tokens de la phrase exemple et leur statut de tokenisation

![](resources/test1.tok.png)

SimpleWord : consultation du dictionnaire de langue
---------------------------------------------------

Ressources utilisées
:   Dictionnaire de langue, table de caractères.

Description
:   Il s'agit, pour chaque token, d'interroger le dictionnaire de langue
    afin d'y récupérer la liste des catégories grammaticales possibles à
    affecter au token. Dans le cas où le token n'existe pas, on
    interroge le dictionnaire avec sa forme désaccentuée. Le
    dictionnaire possède un lien vers les entrées réaccentuées, ce qui
    permet de retrouver le mot d'origine.

    > ex : "fois" donne les informations[^1] :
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

    Le dictionnaire peut également contenir des entrées concaténées,
    comme "It's =\> It + is" en anglais. Dans ce cas, le token est
    remplacé par 2 tokens, un pour chaque composant de l'entrée
    concaténée.

    La figure ? montre un extrait du graphe après accès au dictionnaire.
    Pour chaque noeud, on voit son numéro, sa forme de surface (tel
    qu'il apparaît dans le texte), son lemme (forme du dictionnaire), la
    liste de ses catégories possibles (ici les microcatégories, c'est à
    dire des catégories plus fines nom ou verbe et qui donnent des
    informations sur la position du token dans le texte, comme pré ou
    post-verbal, par exemple) et les valeurs numériques des propréités
    linguistiques du token. Ces valeurs numériques sont une
    représentation codée sur un entier (donc compacte et rapide à
    manipuler) de l'ensemble des informations morphologiques du token
    (macro et micro-catégorie, temps, genre, nombre, etc.). Une API
    spéciale permet de manipuler ces codes, accéder aux valeurs
    internes, etc.

    Tous les tokens qui n'ont pas été trouvés dans le dictionnaire, ni
    sous leur forme de surface ni dans leur forme désaccentuée restent
    inchangés, c'est à dire sans informations linguistiques.

![](resources/test1.sw.png)

HyphenWord : découpage des mots à tirets
----------------------------------------

Ressources utilisées
:   Dictionnaire de langue, table des caractères

Description de la tâche
:   Il s'agit, pour tous les mots à tirets (i.e. comportant un '-') sans
    informations linguistiques, de les découper et chercher chaque
    partie dans le dictionnaire. Attention, il est possible qu'un mot à
    tiret existe dans le dictionnaire, par exemple "plate-forme". Dans
    ce cas il est traité à l'étape précédente. Ici ne sont traité que
    les mots qui n'ont pas déjà d'informations linguistiques.

    > ex: "israelo-palestinien" n'existe pas dans le dictionnaire. Donc
    > il sera découpé en "israelo" et "palestinien" qui existent dans le
    > dictionnaire.

    Le traitement vérifie également si le premier mot n'est pas un
    préfixe connu. Les préfixes sont suivis d'un '-' dans le
    dictionnaires. Par exemple, il existe une entrée "franco-" dans le
    dictionnaire qui attribut des catégories différentes de "franco"
    (sans '-' le mot pourrait être une réaccentuation vers un nom propre
    alors que dans un mot à tiret c'est impossible, il est donc
    important d'en tenir compte).

![](resources/test2.hyphen.png)

Reconnaissance d'expression idiomatiques
----------------------------------------

Ressources utilisées
:   Règles d'expressions idiomatiques

Description de la tâche
:   Cette tâche consiste à détecter plusieurs tokens qui constituent une
    expression idiomatique et à les rassembler dans un seul token.

    > ex: Il a démarré sur les chapeaux de roues.
    >
    > "sur les chapeaux de roues" est une expression idiomatiques, les 5
    > tokens seront donc remplacé par 1 seul qui recevra la catégorie
    > adverbe.

    L'exemple de la figure ci-dessus montre que les noeuds d'origine
    sont conservés. Nous verrons plus loin que le lien entre le nouveau
    noeud et ceux-ci est stocké dans un autre graphe, appelé graphe
    d'annotation.

    Une expression idiomatique peut être reconnues sur des formes de
    surface contigues, comme l'exemple précédent, mais également sur des
    lemmes, et pour des expressions non contigues. C'est le cas de
    beaucoup d'expressions et aussi des verbes pronominaux.

    > ex: Il s'est trompé.
    >
    > ici le verbe pronominal "se tromper" est une expression
    > idiomatique

    Une expression idiomatique peut être absolue ou non. Une expression
    absolue, quand elle sera reconnue, sera remplacée par un token,
    alors que si elle n'est pas absolue, on ajoutera une alternative
    dans le graphe sans supprimer les noeuds de départ. Certaines
    expressions idiomatiques ne sont pas absolues

    > ex : Nous nous trompons, nous trompons nos maris, il n'y a pas de
    > raison.
    >
    > "nous trompons" est une expression idiomatique qui reconnait un
    > verbe pronominal. Cette expression n'est pas absolue. Dans le
    > début de l'exemple il s'agit bien du verbe pronominal, dans le
    > deuxième cas non.

![](resources/test3.ie.png)

Traitement des mots inconnus
----------------------------

Ressources utilisées
:   Liste des catégories par défaut (default-fre.txt)

Description de la tâche
:   Ce traitement consiste à assigner à chaque token restant sans aucune
    information linguistique des catégories par défaut en fonction de
    son statut de tokenization. C'est à ce niveau que sont traités les
    nombres en chiffres arabes et romain, mais également les acronymes
    et tous les mots qui ne sont pas dans le dictionnaire. Ainsi les
    mots commençant par une majuscule seront étiquetés nom propre, ainsi
    que les acronymes. Les nombres pourront recevoir les catégories
    déterminant numéral cardinal, pronom numéral cardinal, etc.

    L'association entre les statuts de tokenisation et les catégories
    est effectuée au niveau des sources du dictionnaire d'analyse.

Reconnaissance d'entités nommées
--------------------------------

Ressources utilisées
:   Règles d'entitées nommées.

Description de la tâche
:   La reconnaissance des entitées nommées consiste à identifier les
    dates, lieu, heures, expressions numériques, produits, évènements,
    organisations, présentes sur un ou plusieurs tokens, et à les
    remplacer par un seul token. Contrairement au traitement des
    expressions idiomatiques, le traitement des entitées nommées
    conserve les anciens tokens. Cette reconnaissance se base sur un
    ensemble de listes et de règles. On utilise des listes de lieu, de
    prénoms, l'organisation, etc. Les règles permettent d'utiliser
    cetains déclencheurs (comme "Monsieur ...", ou "la société ...". La
    syntaxe complète de ces règles est décrite dans le document
    [Spécifications du format des règles pour la construction
    d'automates de reconnaissance d'expressions](specif_regles.html). Il
    faut noter que le même moteur de règles est utilisé aussi bien pour
    la reconnaissance des expressions idiomatiques, l'analyse syntaxique
    en dépendances ou encore le peuplement d'ontologies.

    Dans le cas de l'analyse du Français, le traitement des entitées
    nommées se trouve avant la désambiguisation, ce qui n'est pas le cas
    dans toutes les autres langues.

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
    Il faut aussi noter que on peut étendre la notion au-delà des pures
    entitées "nommées". On peut repérer de la meme manière les entités
    spécifiques à un domaine ; on parle alors d'Entités Spécifiques. Par
    exemple, dans le domaine aéronautique, on aura des types d'entités
    comme "compagnie aérienne", "constructeur aéronautique", "modèle
    d'avion", etc. Cette acception n'est pas généralement répandue dans
    le domaine. En cas de communication avec l'extérieur, il faut donc
    l'expliciter.

La description des entités nommées est l'occasion d'introduire une
structure de données utilisée en divers endroits de l'analyse, le graphe
d'annotation ou AnnotationGraph. Il s'agit d'un graphe dont les noeuds
et les arcs portent des annotations nommées, chaque annotation contenant
un objet quelconque grâce à l'utilisation de la bibliothèque `boost`[^2]
`boost::any`.

L'AnnotationGraph est un outil générique. Dans le cadre de LIMA, nous
avons décidé d'insérer un noeud pour chaque noeud des graphes
AnalysisGraph et PosGraph. Chacun de ces noeuds portent une annotation
indiquant le graphe et le noeud auquel il correspond. Dans la figure ?,
on voit que le noeud 24 correspond au noeud 7 du PosGraph.

La figure montre en haut un extrait de l'AnalysisGraph avant
reconnaissance des entités nommées, en bas à droite le même graphe après
et à gauche l'extrait de graphe d'annotation correspondant. On peut y
voir que les noeuds 2, 3 et 4 de l'AnalysisGraph ont été remplacés par
le noeud 9. Cette information se retrouve dans l'annotation nommée
SpecificEntity du graphe d'annotation, dans son attribut vertices. De
même, les noeuds du graphe d'annotation correspondant aux noeuds 2, 3 et
4 du graphe d'analyse (ici 2, 3 et 4 aussi) sont reliés par un arc
annoté "belongstose" au noeud correspondant à celui de l'entité nommée.

Désambiguisation (PoS Tagging)
------------------------------

Ressources utilisées
:   Matrices de désambiguisations : trigrammes et bigrammes

Description de la tâche
:   Cette tâche consiste à sélectionner la (ou les) catégorie(s)
    valide(s) parmis toutes les catégories grammaticales issues de
    l'analyse morphologique. Pour celà on utilise une matrice de
    trigrammes et de bigrammes, pondérés par leur fréquence. Ces
    matrices sont issues d'un texte annoté. Le programme permet de ne
    garder que les catégories possibles, voire uniquement la catégorie
    la plus probable.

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

    En cas d'erreur de désambiguïsation, un des premiers réflexes à
    avoir est de s'assurer que les bigrammes et trigrammes prévus sont
    bien présents dans la matrice de désambiguisation. Si ce n'est pas
    le cas, il faut enrichir le corpus d'apprentissage avec de nouvelles
    phrases contenant ces n-grammes. Cf. plus loin la section ?.

    Du point de vue des structures de données manipulées, cette étape
    génère un nouveau graphe, du même format que l'AnalysisGraph mais
    dont chaque noeud a une et une seule microcatégorie. Notons que les
    noeuds peuvent malgré tout avoir plusieurs codes car cette étape ne
    désambiguise que la microcatégorie et non les autres attributs comme
    le genre, le temps ou le nombre. Le nouveau graphe s'appelle le
    PosGraph.

    C'est à ce niveau que les nombres qui apparaissent sur les arcs des
    graphes prennent leur sens : il s'agit des trigrammes et bigrammes
    de micro-catégories (dans leur forme codée) qui ne sont pas présents
    dans les matrices. Ainsi, cette information peut permettre de
    comprendre pourquoi une interprétation est choisie plutôt qu'une
    autre et de compléter éventuellement le corpus d'apprentissage avec
    un morceau de texte permettant de compléter les matrices.

![](resources/test4.pos.png)

Reconnaissance des chaînes nominales et verbales
------------------------------------------------

Ressources utilisées
:   Matrice de chaînes nominales et verbales.

Description de la tâche
:   Il s'agit d'identifier les groupes nominaux et groupes verbaux. En
    fait, les groupes dont il s'agit ici vont au delà de l'acception
    habituelle puisque les chaînes relient tous les noeuds en relation
    plus ou moins lointaine avec un nom pour une chaîne nominale ou avec
    un verbe pour une chaîne verbale. Ces chaînes sont utilisés lors de
    la construction des mots composés pour éviter de construire des
    termes contenant des mots issus de chaînes différentes.

    Les chaînes sont définies par un ensemble de catégories pouvant les
    débuter (la catégorie article défini est dans cet ensemble pour les
    chaînes nominales en français, par exemple), un ensemble de
    catégories pouvant les terminer (nom commun, par exemple) et u
    ensemble de transitions possible entre catégories (la transition
    article défini -\> nom commun est possible en français).
    L'algorithme utilisé est assez complexe puisqu'il doit trouver tous
    les chemins de chaînes possibles dans le graphe en évitant les
    chaînes trop courtes ou inclues les unes dans les autres.

Ce module est hérité des versions précédentes de l'analyseur. Il
pourrait probablement être supprimé au prix d'un certain refactoring.

Analyse des dépendances syntaxiques
-----------------------------------

Ressources utilisées
:   Règles d'analyse syntaxique

Description de la tâche
:   L'analyse des dépendances syntaxiques s'appuie sur des règles qui
    permettent la reconnaissance des dépendances syntaxiques en
    fonctions des catégories grammaticales des termes. Ces règles sont
    encore une fois décrites à l'aide de la syntaxe décrite dans le
    document [Spécifications du format des règles pour la construction
    d'automates de reconnaissance d'expressions](specif_regles.html). On
    y utilise particulièrement le mécanisme d'expression de contraintes,
    pour vérifier des choses comme la non préexistance d'une relation de
    dépendance entre les noeuds concernés (pour éviter des bouclages
    infinis), les accords en nombre et en genre entre éléments, etc.

    Les relations de dépendances sont stockées dans une structure de
    données dédiée (nommée DepGraph dans l'AnalysisData) qui est un
    graphe Boost contenant un noeud pour chaque noeud du graphe PosGraph
    et un arc pour chaque relation de dépendance trouvée. Les arcs ont
    pour unique propriété le nom de la relation de dépendance qu'ils
    portent.

        @PrepComp:(@NomCommun|@Inc) (@AdverbePositifDansChaineNominale|@AdjPost|@DetNum|@PrepComp|@NomPropre){0-3} 
           (@NomPropre)?:((@DetIndef)? @Determinant)? (@AdverbePositifDansChaineNominale|@AdjPren|@Prefixe){0-n} 
           ((@Prenom){0-n} (de (la)?)?)? (@NomCommun|@NomPropre|@Inc|$L_ADJ-L_ADJ_QUALIFICATIF_EPITHETE_DETACHEE)
          :COMPDUNOM:
        +!GovernorOf(left.1,"SUBSUBJUX")
        +SecondUngovernedBy(right.4,left.1,"ANY")
        +SecondUngovernedBy(trigger.1,right.4,"ANY")
        +CreateRelationBetween(right.4,left.1,"COMPDUNOM")
        +CreateRelationBetween(trigger.1,right.4,"PREPSUB")
        =>AddRelationInGraph()
        =<ClearStoredRelations()

    Le listing ci-dessus montre une règle utilisée pour repérer les
    compléments du nom, comme dans
    `chat vraiment bête de la très gentille voisine`. Dans ce cas, cette
    règle permettra de créer la relation COMPDUNOM de voisine vers chat
    comme on peut le voir sur la ?.

    On remarquera l'utilisation de la contraine `!GovernorOf` qui
    vérifie que le nom qui sera la cible de la relation n'est pas source
    d'une relation entre noms juxtaposés (car dans ce cas c'est le nom
    cible de cette dernière qui doit être cible de la complémetation).
    On voit aussi l'utilisation de deux fois la contrainte
    `CreateRelationBetween`. Celle-ci crée la relation indiquée dès que
    les deux noeuds concernés sont trouvés durant la recherche et la
    stocke dans une structure temporaire. Si la règle est finalement
    validée, les relations stockées sont finalement ajoutées au graphe
    (action de succès `AddRelationInGraph`); sinon, elles sont oubliées
    (action d'échec `ClearStoredRelations`).

    Les règles d'analyse syntaxique ne sont pas toutes dans un seul
    fichier de règles. En fait, elles ne sont même pas toutes dans un
    unique ProcessUnit (élément du pipeline). Les règles sont réparties
    en plusieurs ProcessUnit et plusieurs actions dans chacun d'eux pour
    des raisons de clarté ou parce que certaines dépendances doivent
    obligatoirement être trouvées avant d'autre pour servir de support à
    l'analyse.

![](resources/test6.sa.png)

Extraction de mots composés
---------------------------

Ressources utilisées
:   Les relations de dépendance trouvées par l'analyse syntaxique à
    exploiter.

Description de la tâche
:   Il s'agit d'extraire les termes complexes présents dans les textes,
    en général des noms composés, comme *ressources en eau* ou *la table
    des caractères de la langue en UTF8*. Cette extraction dépend des
    relations de dépendance entre les termes. Une liste de type de
    relations à utiliser est fixée. Il s'agit des relations liant les
    mots dits pleins[^3] dans les syntagmes nominaux. Les éléments
    trouvés aux extrémités de ces relations sont notés comme des parties
    du mot composé. Le résultat de l'extraction est stocké dans le
    graphe d'annotation. La figure ? plus haut montre un extrait de
    graphe d'annotation représentant un mot composé (ou *compound*).

    Lors d'une analyse avec production des données pour l'indexation
    (réglage par défaut des outils analyzeText et analyzeXmlDoxument),
    ces mots composés sont convertis en BoWTerms récursif ayant, à
    chaque niveau, pour tête la cible des relations de ce niveau et pour
    extensions les sources de ces relations, sources qui peuvent
    elles-même être têtes de termes complexes si elles sont cibles de
    relations dans le graphe. Avec l'exemple ci-dessus, on obtient le
    BoWTerm suivant (les étoiles représentent les têtes) :
    `(table* (caractère* langue UTF8) )`, en supposant que *langue* et
    *UTF8* sont compléments de *caractère* et *caractère* complément de
    *table*.

Autres traitements linguistiques
================================

Desagglutination (allemand)
---------------------------

Ressources utilisées
:   -   *desagglutination categories* : liste des correspondances de
        catégories pour la désagglutination

    -   *desagglutination delimiters* : liste des délimiteurs possibles
        entres les agglutinations

Description de la tâche
:   Ce traitement consiste à chercher si un token est une agglutination
    de plusieurs tokens, éventuellement séparés par un délimiteur. Les
    tokens sont cherchés dans le dictionnaire de langue, les délimiteurs
    possibles sont spécifiés dans une ressource. Les mots agglutinés
    sont des mots pleins. Concrètement, le mot global prend les
    catégories possibles du dernier composant agglutiné. Ces catégories
    sont exploitées par le désambiguiseur, puis un second traitement
    (DesagglutionExpander) permet de séparer les composant afin
    d'extraire les parties.

> ex : Vorlesungsbetrieb =\> Vorlesung + (s) + betrieb
>
> 'Vorlesung' et 'betrieb' sont 2 mots pleins du dictionnaire. 'betrieb'
> peut être V ou NC, le mot agglutiné prend les catégories possible du
> dernier composant, donc V ou NC.

HyperwordStemmer (arabe)
------------------------

Ressources utilisées
:   Dictionnaires de proclitiques, d'enclitiques et de radicaux
    (dictionnaire de langue).

Description de la tâche
:   Ce traitement est utilisé pour décomposer les mots formés avec un
    proclitique, un enclitique et un radical. Les proclitiques et
    enclitiques sont extraits de dictionnaires spécifiques.

ChineseSegmenter (chinois)
--------------------------

Ressources utilisées
:   Dictionnaire de langue

Description de la tâche
:   Ce traitement est utilisé pour proposer des découpages des phrases
    en chinois. Le principe est de découper la phrase au fur et à mesure
    avec des mots trouvés dans le dictionnaire. On ne retient que les
    découpages contenant un nombre minimal de mots, avec une tolérance
    paramétrable (par exemple pour une tolérance de 1 si le chemin
    minimal contient 5 mots, on retient les chemins de longueur 5 et 6).
    Les segmentations extraires sont ensuite filtrées par la
    désambiguisation. Une variante est utilisée pour le japonais.

Les Ressources
==============

Table de caractères et automate de découpage
--------------------------------------------

Il s'agit du fichier 'tokenizerAutomaton-fre.xml'. Ce fichier contient
la table des caractères de la langue en UTF8, et pour chaque caractère
sa désaccentuation.

On y trouve également la définition de l'automate de découpage, au
format XML. Sa structure est assez complexe. Un refactoring est prévu.

Dictionnaire de langue
----------------------

Le dictionnaire de langue contient pour chaque mot de la langue,
l'ensemble des informations linguistiques possible pour ce mot. Les
informations linguistiques peuvent être :

-   lemme, forme normalisée, propriétés linguistiques (genre, nombre,
    catégories grammaticales)

        intérogation du dictionnaire pour le mot : "cours" :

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

Le dictionnaire binaire utilisé pendant l'analyse est généré à partir
d'une liste de mots simples qui sont fléchis de façon à produire
l'ensemble des formes possibles de la langue. Cette liste de forme est
ensuite enrichie de diverses informations puis compilée. L'ensemble de
cette procédure fera l'objet d'un document séparé, encore à écrire...

Expressions idiomatiques
------------------------

Les expressions idiomatiques sont des automates, au même titre que les
règles de reconnaissance des entitées nommées et de l'analyse syntaxique
ci-après. Seulement, nous disposons d'un format d'entrée simplifié :

    D;;A;Porto;Porto Rico;nom propre féminin;
    D;;A;[S]&Ministre;[J]Premier [S]&Ministre;nom masculin;Premier Ministre
    D;;;beau;[V]&avoir (D) beau faire;verbe intransitif;avoir beau faire

Dans ce format, on trouve plusieurs champs séparés par des ';'.

-   1er champ : un identifiant indiquant la provenance ;

-   2ème champ : non utilisé ;

-   3ème champ : A indique une expression idiomatique absolue ;

-   4ème champ : le déclencheur : token de l'expression déclencheur de
    la règle ;

-   5ème champ : l'expression idiomatique ;

-   6ème champ : la catégorie grammaticale ;

-   7ème champ : la normalisation.

Matrices de désambiguisation
----------------------------

Les matrices de désambiguisation sont un ensemble de trigrammes (ou de
bigrammes) accompagnés de leur fréquence. Un trigramme est une
succession possible de 3 catégories grammaticales. Pour construire ces
ressources linguistiques nous utilisont des corpus annotés et
désambiguisés, c'est à dire où pour chaque token on précise la bonne
catégorie grammaticale.

Exemple : extrait de corpus annoté

    le      Dad
    plan    Ncg
    de      Ss
    fermeture       Ncg
    de      Sg
    l'      Dad
    usine   Ncg

De ce texte annoté sont extraits les successions de catégories, qui
seront ensuite regroupées et comptabilisés dans les matrices de
trigrammes et bigrammes. La correspondance entre les noms de catégories
utilisés dans ces corpus et les noms de catégories internes sont
indiquées dans un fichier nommé `code_symbolic2lic2m.txt` présent dans
le même répertoire que le fichier du corpus.

Règles pour entités nommées et dépendances syntaxiques
------------------------------------------------------

La reconnaissance des entitées nommées et des dépendances syntaxiques
s'appuie sur des règles d'automates. Dans le cas des entitées nommées,
les règles sont construites à partir de listes de mots (prénoms, villes,
pays ...) ainsi que de règle de structures utilisant éventuellement des
déclencheurs (Monsieur, société, ...). Les règles concernant les
dépendances syntaxiques sont essentielles basées sur la structure
syntaxique de la phrase et s'appuient sur les catégories grammaticales
reconnues par le système. La syntaxe des règles est décrite ici:
[Spécifications du format des règles pour la construction d'automates de
reconnaissance d'expressions](specif_regles.html).

Le programme pour compiler un fichier de règles est compile-rules. Il
s'utilise ainsi :

compile-rules --language=\<lang\> --output=\<binary output file\>
\<rules input file\>

[^1]: Tous les exemples d'accès au dictionnaire de langue sont réalisés
    à l'aide du programme `composedDict`, par exemple avec la commande
    "`composedDict --language=fre --dicoId=mainDictionary --key=fois`"

[^2]: boost est une collection de bibliothèques C++ développées dans
    l'optique d'être intégrées à une future version de la bibliothèque
    standards du C++. Les outils qu'elle contient comportent entre
    autres une bibliothèque de reconnaissance d'expressions régulières,
    une bibliothèque de gestion des dates et heures ou encore une
    bibliothèque de gestion de graphes. C'est d'ailleurs cette Boost
    Graph Library (BGL) qui est utilisée dans LIMA pour stocker tous les
    graphes manipulés.

[^3]: Un mot plein est un mot qui porte une information sémantique en
    lui-même. On classe en général comme mots pleins le noms, les verbes
    et les adjectifs. Par contraste, les mots vides sont ceux qui ne
    réfèrent pas directement un concept, comme les articles ou les
    prépositions, par exemple.
