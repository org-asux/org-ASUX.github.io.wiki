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

### Setup steps
1. <b>`git clone https://github.com/org-asux/org.ASUX.git`</b> 
2. <b>`cd org.ASUX`</b>
3. Do an "install" as: <b>`./install`</b>
   <br>Not really any "installation".. Just, checks to see if the software will run, with the right versions
   <br>Please pay attention to the messages (from <em>./install</em> command)!
4. based on your preferences (`/bin/sh` versus `Node.js`):
    - (/bin/sh) <b>`./asux.sh .. .. ..`</b>
    - (Node.JS)
        - <b>`npm install -g commander`</b>
             <br>Run the above command only once!!  This script <em>could</em> do it on your behalf.. but, NOT a good practice!  Finally, based on your O/S, you may have to PREFIX the above entire-command with `sudo `
        - <b>`node asux.js .. .. .. ..`</b>
        - <b>`node asux .. .. .. ..`</b> (Note: A simpler alternative, where `.js` suffix is not required)
4. You'll find it easier to add the folder containing `asux` or `asux.js` into your PATH.
<br>otherwise your'll be starting ALL your commands like:
<br>(Node.js) &nbsp; `node ~/org.ASUX/asux ..` or
<br>(Shell) &nbsp; `~/org.ASUX/asux.sh ..`

ATTENTION: I'm assuming Node.JS is preferred by everyone - over /bin/sh.
<br>If you hate Node/Javascript and ONLY prefer /bin/sh, then simply replace `node asux.js` with `asux.sh` in the examples within this wiki.

That's it.

For the 1st time, the command in step 4 will download everything it needs (all of the Java-compiled-code securely from Maven Central-Repo, if you have Maven, .. or .. .. via Github <b>insecurely</b>, if No Maven).

# Examples

See separate Wiki page for YAML commands @ [https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Command-line-Examples](https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Command-line-Examples)
<br>- - for all <b>`node asux.js yaml ..`</b> commands

# JavaDocs for the Java-code project

[org.ASUX.common](https://www.javadoc.io/doc/org.asux/common/1.1 )

[org.ASUX.YAML](https://www.javadoc.io/doc/org.asux/yaml/1.0 )

[org.ASUX.YAML.NodeImpl](https://www.javadoc.io/doc/org.asux/yaml.nodeimpl/1.0 )


-end-