# Configuration Command
Note: You must be IN the `org.ASUX` folder (which is created when you download the `org.ASUX` project,

| Configuration-Command  | Explanation |
| ------------- | ------------- |
| `./install`  | Will show you how to install `NODE.JS`<br>Will also tell you what's missing on your server (to run this tool)  |
| `./install secure`  | If you want the security of downloading the Java-JARs from `Maven-Central`<br>before running any command.<br>WARNING: The Node.JS and SH-scripts are insecure by definition.<br>See also "Security" Wiki-page  |
| `./install --uberjar` | Use the single all-inclusive Java-JAR file that comes along with the project.<br>WARNING: No warranties protecting against hacked GitHub account |
| `./install --no-uberjar` | Same as `./install secure` |
| `./install --offline`<br>or<br>`./install --no-internet` | Use this to ensure none of the scripts or Java-code will attempt to access Internet.<br>Useful, to prevent "internet access timeouts". |
| `./install --online`<br>or<br>`./install --internet` | opposite of above. |
| `./install --no-maven`<br>`./install --local` | For those who will _ONLY_ allow Node.js and Java, but NO Maven! |
| `./install --maven`<br>or<br>`./install --no-internet` | opposite of above. |


***

# Configuration Files

