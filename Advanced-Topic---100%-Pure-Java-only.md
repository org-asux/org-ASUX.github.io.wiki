- The Node.JS and JS code within ASUX.org packages are for convenience (for frequent cmd-line use)
- The real functionality is 100% in Java only

## Maven Build - very simple!
`<dependency>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`	<groupId>org.asux</groupId>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`	<artifactId>yaml.nodeimpl</artifactId>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`	<version>1.x</version>`<br>
`</dependency>`<br>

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

## How to Read/projection YAML
- Code to copy (incl. java-import statements) is in CmdInvoker.java in Java-Package org.ASUX.YAML.NodeImpl in org.ASUX.NodeImpl project.
  - Look inside `processCommand()` method, starting the line # 178 (`switch` statement).
  - To pass “command-line” options to the Java logic, see line 164 & the PoJo class: `org.ASUX.yaml.CmdLineArgs`

`org.yaml.snakeyaml.nodes.Node inputNode =` .. .. // see getDataFromReference() method<br>
`NodeTools nodetools = (NodeTools) super.getYAMLImplementation();`<br>
`ReadYamlEntry readcmd = new ReadYamlEntry( verbose, showStats` /* boolean */`, nodetools.getDumperOptions() );`<br>
`readcmd.searchYamlForPattern( inputNode, “/my/**/yaml/*/path”,  "/" `/* yamlPatternDelimiter */` );`<br>
`org.yaml.snakeyaml.nodes.Node outputStr = readcmd.getOutput();`

### How to Update/Modify YAML
See full details (incl. java-import statements) `@ CmdInvoker.java` in Java-Package `org.ASUX.YAML.NodeImpl` in `org.ASUX.YAML.NodeImpl` project.

Look inside `processCommand()` method, starting the line # 178 (`switch` statement).