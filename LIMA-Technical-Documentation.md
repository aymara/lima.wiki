# LIMA configuration files
LIMA configuration files are searched in the folder pointed to by the LIMA_CONF environment variable. If it not defined,  they are searched in the /usr/share/lima/conf folder (under GNU/Linux). This can be overridden on the command line using the --config-dir parameter.

The main configuration files are lima-common.xml and lima-analysis.xml. This can be overridden on the command line using the --common-config-file and the --lp-config-file  parameters respectively.  lima-common.xml defines some general information common to all languages and the names of the files defining language specific data (by default lima-common-&lt;lang>.xml  for the lang language). lima-analysis.xml defines the names of the files describing language specific pipelines and process units (by default lima-lp-&lt;lang>.xml  for the lang language). It also defines a mapping between global and language specific pipeline names.

The file that you will mainly have to look at to change the behavior of LIMA  on a given &lt;lang> language is lima-lp-&lt;lang>.xml.

The last configuration file, that can be very helpful to help debugging LIMA is the log4cpp.properties file. It allows to activate several levels of debugging information.

All LIMA XML configuration files have the following structure:

```xml
<?xml version='1.0' encoding='UTF-8'?>
<modulesConfig>
<module name="moduleName">
    <group name="groupName">
        <param key="paramName" value="param value"/>
      <list name="listName">
        <item value="1st item value"/>
        <item value="2nd item value"/>
        <item value="..."/>
      </list>
      <map name="mapName">
        <entry key="FirstKey" value="1st key value"/>
        <entry key="SecondKey" value="2nd key value"/>
        <entry key="..." value="..."/>
      </map>
    </group>
    <group name="...">
      ...
    </group>
</module>
<module name="...">
...
</module>
</modulesConfig>
```

One can include configuration data from external files with the following syntax:

```xml
    <group name="include">
      <list name="includeList">
        <item value="<filename to include>/<module name to include>"/>
      </list>
    </group>
```

This must be  placed as a child of a module tag. This will include the content of the target module in the target file into the current module where the include statement is.

## lima-common-&lt;lang>.xml

## lima-analysis.xml

## lima-lp-&lt;lang>.xml

This is the file defining all processing done during linguistic analysis and  the resources they use. It contains  two modules: `Processors` for pipelines and process  units and `Resources` for the linguistic resources.  

### The `Processors` module

It contains several groups in four categories:
1. Definition of pipelines
2. Definition of process units
3. Definition of loggers
4. Definition of dumpers

In fact loggers and dumpers are kind of process units but with a special role, respectively to write log messages tracing the results of some process units and to write or print final results.

Each group has a name and a class, which is the identifier of the C++ class to instantiate using the dedicated factory.
 
The pipeline groups are  all of the class `ProcessUnitPipeline`:
```xml
    <group name="main" class="ProcessUnitPipeline" >
```
They contain one list named `processUnitSequence` whose items are the names  of process units, loggers and  dumpers. When a pipeline is selected (`main` by default or the one selected with the `--pipeline=` or `-p`option), its elements are executed in sequence. There is no check of the possible dependencies between units. This is the role of the user to define coherent sequences. 

Process units listed here are defined

The beginning of   the `main` pipeline at the time of this writing is: 
```xml
    <group name="main" class="ProcessUnitPipeline" >
      <list name="processUnitSequence">
        <!--item value="beginStatusLogger"/-->
        <item value="flattokenizer"/>
        <item value="regexmatcher"/>
        <!--item value="fullTokenXmlLoggerTokenizer"/-->
        <item value="simpleWord"/>
        <item value="hyphenWordAlternatives"/>
        <item value="idiomaticAlternatives"/>
```
As you can see, several elements are commented out. Some of them are pipeline units that can be activated to do more  things, like semantic analysis. The others are loggers that one can activate to see the results of previous modules and dumpers alternative to the default one, the conllDumper. Note that there can  be several dumpers activated. Note also that some dumpers need to use a handler different than the default one. This is set with the `--dumper=` or `-d` parameter. 

The  other existing pipelines (but one can define others) are:
* limaserver:  the pipeline for the LIMA HTTP/JSON server;
* easy: produce output for the Easy parsers evaluation campaign;
* none: an empty pipeline that does nothing, for tests.

All other `Processors` groups have parameters specific to each class. Some of the parameters are references to linguistic resources defined in the next module. Processors details are described on a [dedicated page](ProcessUnits).

### The `Resources` module

```xml
<!-- ******************************************
  Definition of Resources
*********************************************** -->
  <module name="Resources">
    <group name="include">
      <list name="includeList">
        <item value="SpecificEntities-modex.xml/resources-fre"/>
      </list>
    </group>

    <group name="FsaStringsPool">
      <param key="mainKeys" value="globalFsaAccess"/>
    </group>
    <group name="flatcharchart" class="FlatTokenizerCharChart">
      <param key="charFile" value="LinguisticProcessings/fre/tokenizerAutomaton-fre.chars.tok"/>
    </group>
    <group name="mainDictionary" class="EnhancedAnalysisDictionary">
      <param key="accessKeys" value="globalFsaAccess"/>
      <param key="dictionaryValuesFile" value="LinguisticProcessings/fre/dicoDat-fre.dat"/>
    </group>
    <group name="globalFsaAccess" class="FsaAccess">
      <param key="keyFile" value="LinguisticProcessings/fre/dicoKey-fre.dat"/>
    </group>
    <group name="dictionaryCode" class="DictionaryCode">
      <param key="codeFile" value="LinguisticProcessings/fre/code-fre.dat"/>
      <param key="codeListFile" value="LinguisticProcessings/fre/codesList-fre.dat"/>
    </group>
    <group name="idiomaticExpressionsRecognizer" class="AutomatonRecognizer">
      <param key="rules" value="LinguisticProcessings/fre/idiomaticExpressions-fre.bin"/>
    </group>
    <group name="trigramMatrix" class="TrigramMatrix">
      <param key="trigramFile" value="Disambiguation/trigramMatrix-fre.dat"/>
    </group>
    <group name="bigramMatrix" class="BigramMatrix">
      <param key="bigramFile" value="Disambiguation/bigramMatrix-fre.dat"/>
    </group>
    <group name="stopList" class="StopList">
      <param key="file" value="LinguisticProcessings/StopLists/stopList-fre.dat"/>
    </group>
    <group name="frequencyDictionary" class="CompactDict16">
      <param key="dictionaryKey" value="Reformulation/frequency-dico-fre-keys.dat"/>
      <param key="dictionaryValues" value="Reformulation/frequency-dico-fre-val.dat"/>
    </group>
    <group name="chainMatrix" class="SyntagmDefinitionStructure">
      <param key="file" value="SyntacticAnalysis/chainsMatrix-fre.bin"/>
    </group>
    <group name="pass1HomoSyntagmaticRelationRules" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/rules-fre-homodeps-pass1.txt.bin"/>
      <param key="applySameRuleWhileSuccess" value="true"/>
    </group>
    <group name="pass2HomoSyntagmaticRelationRules" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/rules-fre-homodeps-pass2.txt.bin"/>
      <param key="applySameRuleWhileSuccess" value="true"/>
    </group>
    <group name="pass0HomoSyntagmaticRelationRules" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/rules-fre-homodeps-pass0.txt.bin"/>
      <param key="applySameRuleWhileSuccess" value="true"/>
    </group>
    <group name="pleonasticPronouns" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/rules-fre-pleonasticPronouns.txt.bin"/>
      <param key="applySameRuleWhileSuccess" value="true"/>
    </group>
    <group name="compoundTensesRules" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/rules-compoundTense.txt.bin"/>
      <param key="applySameRuleWhileSuccess" value="true"/>
    </group>
    <group name="simplifyAutomatonFirst" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/simplification-first-rules-fre.txt.bin"/>
    </group>
    <group name="simplifyAutomaton" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/simplification-rules-fre.txt.bin"/>
    </group>
    <group name="simplifyAutomatonCoord" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/rules-fre-coord.bin"/>
    </group>
    <group name="simplifyAutomatonLast" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/simplification-last-rules-fre.txt.bin"/>
    </group>
    <group name="heteroSyntagmaticRelationRules" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/rules-fre-heterodeps.txt.bin"/>
    </group>
    <group name="l2rDummyRules" class="AutomatonRecognizer">
      <param key="rules" value="SyntacticAnalysis/l2rDummy-fre.bin"/>
    </group>
    <group name="selectionalPreferences" class="SelectionalPreferences">
      <param key="file" value="SyntacticAnalysis/selectionalPreferences-fre.bin"/>
    </group>
    <group name="automatonCompiler" class="AutomatonRecognizer">
      <param key="rules" value=""/>
    </group>
    <group name="bowTextWriter" class="BowTextWriter"/>
    <group name="bowTextXmlWriter" class="BowTextXmlWriter"/>
    <group name="bowTextHandler" class="BowTextHandler"/>
    <group name="bowDocumentHandler" class="BowDocumentHandler"/>
    <group name="simpleStreamHandler" class="SimpleStreamHandler"/>
    <group name="xmlSimpleStreamHandler" class="SimpleStreamHandler"/>    
    <group name="fullXmlSimpleStreamHandler" class="SimpleStreamHandler"/>    
    <group name="xmlDocumentHandler" class="xmlDocumentHandler"/>
  </module>
</modulesConfig>

```

## log4cpp.properties
This file is  in the log4j format. It allows to setup several categories defined in the C++ code. Each debug message is  emitted  in one category and at one level. If the level set for  this category in the log4cpp.properties file is lower   or equal to this category, then the message is printed on the standard output.

The levels are: 
`NOTSET < TRACE < DEBUG < INFO < NOTICE < WARN < ERROR < CRIT < ALERT < FATAL = EMERG`

Note that the destination of  each category (file, standard output, system logs, etc.) should be configurable, but  it is not the case currently.

# LIMA plugins mechanism

# The factories of factories design pattern
