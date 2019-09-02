# Command to change confirmation
Note: You must be IN the `org.ASUX` folder (which is created when you download the `org.ASUX` project,

| Configuration-Command  | Explanation |
| ------------- | ------------- |
| `./install`  | Will show you how to install `NODE.JS`<br>Will also tell you what's missing on<br>your server (to run this tool)  |
| `./install secure`  | If you want the security of downloading the<br>Java-JARs from `Maven-Central`<br>before running any command.<br>WARNING: The Node.JS and SH-scripts are insecure by definition.<br>See also "Security" Wiki-page  |
| `./install --uberjar` | Use the single all-inclusive Java-JAR file<br>that comes along with the project.<br><br>WARNING: No warranties to protect you if this<br>GitHub-account is hacked. |
| `./install --no-uberjar` | Same as `./install secure` |
| `./install --offline`<br>or<br>`./install --no-internet` | Use this to ensure none of the Node.JS or SH scripts or..<br> .. the Java-code will attempt to access Internet.<br>FYI: This is Useful, to prevent "internet access timeouts"<br>in isolated servers.|
| `./install --online`<br>or<br>`./install --internet` | opposite of above. |
| `./install --no-maven`<br>`./install --local` | For those who will _ONLY_ allow Node.js and Java, but NO Maven! |
| `./install --maven`<br>or<br>`./install --no-internet` | opposite of above. |


***

# Configuration Files

There is _ONLY_ one set of configuration files that the end-user ("you") can edit -- to influence this org.ASUX toolset.
This is available _SPECIFIC_ to generation of AWS (Amazon Web-Services) CloudFormation-YAML generation.

See [wiki/AWS-CloudFormation-YAML-generation:-Your-Company-specific-configuration](https://github.com/org-asux/org-ASUX.github.io/wiki/AWS-CloudFormation-YAML-generation:-Your-Company-specific-configuration)

All other org.ASUX tools do NOT have any configuration file!
