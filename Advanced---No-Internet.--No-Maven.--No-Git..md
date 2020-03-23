Do you want to take tarball of entire org.ASUX project to Planet “[https://www.starwars.com/databank/kamino](Kamino)” where you live alone?
Sure!  From the top-folder of the untar-ed folders, run the command<br>
	`$ cd ~/.asux.org`<br>
	`$ ./install --no-internet --no-maven --uberjar`<br>
To undo the above (as you can guess):  `./install --internet --maven --no-uberjar`

If you choose Not to use Maven, you need to trust what Git downloaded for you.
The JARs used are in lib/. folder.

If you do Not want to use “command-line Git”, execute the same ./install command above.
