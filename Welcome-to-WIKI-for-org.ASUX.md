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
- (Must have) <b>`OpenJDK`</b> .. .. or Oracle's official `Java 9` (or Oracle's `Java 11` or higher)
- (Must have) <b>`Git`</b> ([https://git-scm.com/downloads](https://git-scm.com/downloads))
- (Your preference) `/bin/sh` - versus - <b>`Node.JS`</b>

### Optional Downloads
- (Your preference) <b>`Maven`</b> .. .. so you can better trust the code you are going to run<br>(as compiled java-code/JARs can be pulled from Maven Central-Repo)

### Setup steps
1. <b>`mkdir ~/github`</b>
2. <b>`cd ~/github`</b>
3. <b>`git clone https://github.com/org-asux/org.ASUX.git`</b> 
4. <b>`cd org.ASUX`</b>
5. based on your preferences (`/bin/sh` versus `Node.js`):
    - (/bin/sh) <b>`./asux .. .. ..`</b>
    - (Node.JS)
        - <b>`npm install -g commander request sync-request`</b>
        - <b>`node asux.js .. .. .. ..`</b>
6. You'll find it easier to add the folder containing `asux` or `asux.js` into your PATH.
<br>otherwise your'll be starting all your commands like:
<br>(Shell) &nbsp; `~/github/org.ASUX/asux ..` or
<br>(Node.js) &nbsp; `node ~/github/org.ASUX/asux.js ..`

ATTENTION: I'm assuming Node.JS is preferred by everyone - over /bin/sh.
<br>If you prefer prefer /bin/sh, then simply replace `node asux.js` with `asux` in the examples within this wiki.

That's it.

For the 1st time, the command in step 5 will download everything it needs (all of the Java-compiled-code securely from Maven Central-Repo, if you have Maven, or .. .. via Github <b>insecurely</b>).

# Examples

See separate Wiki page for YAML commands @ [https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Command-line-Examples](https://github.com/org-asux/org-ASUX.github.io/wiki/YAML-Command-line-Examples)
<br>- - for all <b>`node asux.js yaml ..`</b> commands

# JavaDocs for the Java-code project

[Javadocs](https://github.com/org-asux/org-ASUX.github.io/blob/master/docs/javadocs/org.ASUX.yaml/index.html) for org.ASUX.yaml Java project.. which contains all the processing logic.

-end-