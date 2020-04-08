Do you want to take tarball of entire org.ASUX project to Planet “[Kamino](https://www.starwars.com/databank/kamino)” where you live alone?
Sure!  After you untar the folders, run the commands<br>
	`$ cd org.ASUX`<br>
	`$ ./install --no-internet --no-maven --uberjar`<br>
	`$ ./install`<br>
To undo the above (as you can guess):  `./install --internet --maven --no-uberjar`

If you choose Not to use Maven, you need to trust what Git downloaded for you.
The JARs used are in lib/. folder.

<b>If you do Not want to use “command-line Git or Maven”, execute the same `./install` command above.</b>
