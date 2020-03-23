# Welcome to the org.ASUX wiki!

# Contents:
- <b><a href="https://groups.google.com/forum/#!forum/asuxorg">Get Help / SUPPORT (Google Groups)</a></b>
- <b><a href="#user-content-windows-users">Link for Windows users</a></b>
- <b><a href="#user-content-quick-simple-start">Quick Simple Start</a></b>
- <b><a href="https://github.com/org-asux/org-ASUX.github.io/wiki/Examples">Examples</a></b>
- <b><a href="#user-content-javadocs-for-the-java-code-project">Javadocs</a></b>

____________________________________________________________________

## Windows users!
Are you a Windows user, who is barely familiar with Java, Node.JS and Git?<br>
[Click here](https://github.com/org-asux/org-ASUX.github.io/wiki/Welcome-Windows-Users) for simple-to-use instructions - to setup your windows laptop, to run this project.

&nbsp;

&nbsp;

# Quick Simple Start!
### Downloads Required
- (Must have) <b>`OpenJDK`</b> .. .. or OpenJDK `Java 8` (or even Oracle's `Java 11`+)
- (Must have) <b>`Git`</b> ([https://git-scm.com/downloads](https://git-scm.com/downloads))
- (Your preference) `/bin/sh` - versus - <b>`Node.JS`v 10+</b><br>
Note: You can run `./install` on an AWS EC2 AMZN-Linux2 instance, to find out what's missing.

### Optional Downloads
- (Your preference) <b>`Maven`</b> .. .. so you can trust the code you will run<br>(FYI: Only if you use MAVEN, then.. Compiled java-code(a.k.a JARs) will be securely pulled from the reputed Maven Central-Repository)

# Installation
2 ways.. ..  #1 using '<b>NPM</b>' (Node Package Manager).  #2 using '<b>Git</b>'.

### Way No.1 (NPM)
`npm install -g @asux.org/cli-npm`

### Way No.2 (Git)
Download and Install Git [https://git-scm.com/downloads](https://git-scm.com/downloads)

`cd`

`git  clone    https://github.com/org-asux/org.ASUX.git`

`cd   org.ASUX`

`./install`

Note: Examples below assume you've chosen Way #1(NPM), so  `asux` command in examples below will work for you.  But, for Way #2(Git), you have to use  `asux.js` instead (and you must ensure you have allowed `./install` in step 5, to configure the path for you).

# Examples

See separate Wiki page for YAML commands @ [https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Command-line-Examples](https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Command-line-Examples)
<br>- - for all <b>`node asux.js yaml ..`</b> commands

# JavaDocs for the Java-code project

[org.ASUX.common](https://www.javadoc.io/doc/org.asux/common/1.1 )

[org.ASUX.YAML](https://www.javadoc.io/doc/org.asux/yaml/1.0 )

[org.ASUX.YAML.NodeImpl](https://www.javadoc.io/doc/org.asux/yaml.nodeimpl/1.0 )


-end-