- The Node.JS and JS code within ASUX.org packages are for convenience (for frequent cmd-line use)
- The real functionality is 100% in Java only

## Maven Build - very simple!
`<dependency>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`	<groupId>org.asux</groupId>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`	<artifactId>yaml.nodeimpl</artifactId>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`	<version>1.x</version>`<br>
`</dependency>`<br>

## How to Query/projection YAML
2 ways:

1. Using JSON as a surrogate for command-line String
2. Without JSON, use Java classes.

### (#1) No JSON!  Use only Java POJO
Code to copy (incl. java-import statements) is in  [CmdInvoker.java](https://github.com/org-asux/org.ASUX.YAML.NodeImpl/blob/master/src/main/java/org/ASUX/YAML/NodeImpl/CmdInvoker.java) in Java-Package `org.ASUX.YAML.NodeImpl` within the [org.ASUX.YAML.NodeImpl](https://github.com/org-asux/org.ASUX.YAML.NodeImpl) project.
  - You need the PoJo class: `org.ASUX.yaml.CmdLineArgsCommon` and its subclasses (for each command)
  - Look inside `processCommand()` method, starting the line # 152 (Beginning of `switch` statement).
  - To pass “command-line” options to the Java logic, see line 164 & 

Example: For Querying YAML..

`org.yaml.snakeyaml.nodes.Node inputNode =` .. .. // see getDataFromReference() method<br>
`NodeTools nodetools = (NodeTools) super.getYAMLImplementation();`<br>
`ReadYamlEntry readcmd = new ReadYamlEntry( verbose, showStats` /* boolean */`, nodetools.getDumperOptions() );`<br>
`readcmd.searchYamlForPattern( inputNode, “/my/**/yaml/*/path”,  "/" `/* yamlPatternDelimiter */` );`<br>
`org.yaml.snakeyaml.nodes.Node outputStr = readcmd.getOutput();`

The above "reads" YAML.  To Delete, Replace, Insert or run Macros.. .. 
See full details (incl. java-import statements) within [CmdInvoker.java](https://github.com/org-asux/org.ASUX.YAML.NodeImpl/blob/master/src/main/java/org/ASUX/YAML/NodeImpl/CmdInvoker.java) in Java-Package `org.ASUX.YAML.NodeImpl` within the [org.ASUX.YAML.NodeImpl](https://github.com/org-asux/org.ASUX.YAML.NodeImpl) project.

Look inside `processCommand()` method, starting the line # 178 (`switch` statement).

### (#2) Using JSON as a substitute for Command-line String

`String cmdAsJsonString = "{`<br>
    `cmdEnum: 'READ',`<br>
    `inputfile: '/tmp/i.yaml',`<br>
    `outputfile: '/user/me/project/newJson.json',`<br>
    `quoteType: "\"",`<br>
`}";`

`org.ASUX.yaml.CmdLineArgsCommon cmdObj = org.ASUX.yaml.JSONTools.toCmdLineArgs( false, cmdAsJsonString );`<br>
`org.ASUX.yaml.Cmd.go( cmdObj );`

NOTE: For single quote, replace last line above with `quoteType: "'"`.  No no-quotes at all, use `quoteType: "none"`.  For "Folded" quotes, use `quoteType: ">"`, etc ..

TIP: Want to read the JSON from a file, that has comments (*gasp*) !?  It takes just 4 lines of code!

`final org.ASUX.common.ScriptFileScanner o = new org.ASUX.common.ScriptFileScanner( verbose );`<br>
`o.openFile( args[ix], true, true );`<br>
`final String jsonString = o.toString();`<br>
`final CmdLineArgsCommon cmdObj = JSONTools.toCmdLineArgs( false, jsonString );`<br>
`org.ASUX.yaml.Cmd.go( cmdObj );`

Optional entries (for _ALL_ YAML-Commands) in the above JSON are:-

`    YAMLLibrary: 'SnakeYAML',`
    `verbose: false,`
    `showStats: false,`
    `offline: false`


Optional entry (for READ YAML-Command) is:-

`    projectionPath: '..'`

Optional entry (for INSERT & REPLACE YAML-Commands) is:-

`    insertFilePath: '/user/me/inputs/newJson.json'`

MACRO YAML-Command has a mandatory entry:

`    propertiesFilePath: '/user/me/properties/KVPairs.txt'`

BATCH YAML-Command has a mandatory entry:

`    batchFilePath: '/user/me/properties/ScriptWithMultipleYAMLCommands.txt'`

## Code Base
All YAML functionality is within 5 GitHub/Maven-Central Projects
  -  <b>org.ASUX.pom</b> - contains the parent POM files.  Nothing more
  -  <b>org.ASUX.common</b> - contains 19 small but highly-refactored/denormalized utility-classes, used across other ASUX projects. Over time, I expect to replace most of this with Apache project code (which does not exist today).
  -  <b>org.ASUX.YAML</b> - the primary library with 8 implementation classes, 2 ENUM clases, 8 “Cmd-line” POJO classes.
Warning: This library needs an underlying YAML implementation (one of the 2 below)
  -  <b>org.ASUX.NodeImpl</b> - this contains subclass-implementation of org.ASUX.YAML abstract classes. This uses org.yaml.snakeyaml (www.yaml.org)
  -  <b>org.ASUX.language.ANTLR4</b> - this contains just 3 “grammer+parsing” classes. Rest of the Java-code is auto-generated from the .g4 “language-definition” configuration files.
     -  `MyYAMLParserVisitor.java`
     -  `MyErrorListener.java`
     -  `MyYAMLParserListener.java`
  -  (Optional) <b>org.ASUX.CollectionsImpl</b> - this is useful ONLY if the YAML is SIMPLE. (Specifically: No special-characters in YAML-files, like “!” or “@“, etc.. ). This uses com/esotericsoftware/yamlbeans


--End of Pg--
