# How to setup your Windows laptop - in just 7 simple steps!

# Downloads Required
You need to Download:-
- (Must have) <b>`OpenJDK`</b> .. .. or OpenJDK  `Java 8` or Oracle's `Java 11` or higher
- (Must have) <b>`Git`</b> ([https://git-scm.com/downloads](https://git-scm.com/downloads))
- (Must have) <b>`Node.JS`</b> version 10 or higher

If you prefer (<em>my interactions with Windows developers over these decades is that they cannot be bothered with doing things securely</em>) .. <br>
.. For ensuring the software you are downloading is relatively reasonably trustworthy, you should install Maven ([http://maven.apache.org/download.cgi](http://maven.apache.org/download.cgi))

# After completing the above.. the Setup steps are
1. open windows command-line
2. `c:> mkdir c:\github`
3. `c:> cd c:\github`
4. <b>`git clone https://github.com/org-asux/org.ASUX.git`</b> 
5. <b>`cd org.ASUX`</b>
6. <b>`npm install commander`</b>
     - No idea why `npm install `<b>`-g`</b>`..  ` successfully completed for me on Windows 10 (no errors at all), but these Node modules were NOT VISIBLE for me on Windows.  It's stupid (between Microsoft & Node.JS).
     - Why am I pointing this out? Well! If you change to a different "current working directory", you have to repeat this step 6 everytime!
     - I'll admit, I do software-development (only for cross-platform verification) on Windows as a User with <b>NO</b> administrative privileges.  Apparently, that is enough to break things.  *ugh*
7. `node asux.js .. .. .. ..`

That's it.

For the 1st time, the command in step 7 will download everything it needs (code securely via Maven Central-Repo if you have Maven, or .. .. via Github/AWS <b>insecurely</b>).

Go to the [Org Home page](https://github.com/org-asux/org-ASUX.github.io/wiki), to see nice examples of what command-line options to use (in step 7 above)

## Alert! For Advanced Users only
if you do NOT want install Microsoft's own official [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).. then, Optionally .. to mimic Linux and it's shell on Windows.. 
1. Go to http://WIN-BASH.SOURCEFORGE.NET
2. Scroll down the above webpage.  You'll see a "tab" titled "**Further Information**".
3. Inside that tab/rectangle, you'll see "Download" link.
4. Download ZIP file, and extract **ALL** files into `C:\bin`
5. In a new COMMAND PROMPT window, type `c:\bin\sh`

Done!

-end-
