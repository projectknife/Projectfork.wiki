All [translations](Translation-Teams) are welcome to be submitted on our transifex project, but before you go and they will be accepted, please follow these simple steps:

### How to contribute ###
1) Have a look at [projectfork project](https://www.transifex.com/projects/p/projectfork-languages/) on transifex if there is already a translation in your language.
* If your language exist, feel free to join the translation team.
* If your language doesn't exist, feel free to create the language.

Please note: To submit something to transifex, you need an account. If you don't have an account, [simply register one](https://www.transifex.com/signup/) - its free!

2) Lets start to translate Projecfork files...
* ...click at your language,
* ...click the desired file.

3) You can use either the transifex online editor (translate every string with the online editor) or upload a translated .ini file (transifex try to read every string of that file - after you've uploaded a file, please review your translation by using the transifex online editor)

4) Fully translated language files find their way in the repository here on github

Related to the file size of the main project maybe for further releases it is planned to zip translations in a separate installable language package or in single language packages.

### Updates on transifex ###
* Resources on transifex will be automatically updated every few hours. (at this time: the source language files "en-GB" from the github master branch will be used for merging)

### Updates on github ###
* at this time: Manual updates from transifex.
* therefore: Only full translated languages will be merged with the dev/master branch.

---------------------------
Developer may find further informations below (how to use the transifex windows client)

### The Transifex-Client for Windows ###
The Transifex Command-line Client is a command line tool that enables you to easily manage your translations within a project without the need of an elaborate UI system.

You can use the command-line client to easily create new resources, map locale files to translations and synchronize your Transifex project with your local repository and vice verca. Translators and localization managers can also use it to handle large volumes of translation files easily and without much hassle.

This short tutorial is for windows only so, there is a version of the transifex client for windows. You can download the latest 0.8 version from http://files.transifex.com/transifex-client/0.8/tx.exe. This executable is standalone and does not need to be installed.

![commands](http://help.transifex.com/_images/txclient-overview.png)

In order that the project on Transifex pulls changes from resource files automatically, there is no need to push the github source files manually.

Downloading translations from Transifex file by file its cumbersome and annoying! Lets make life easier ;)

copy the downloaded tx.exe in your project folder (eg. Projectfork) and open a shell (Windows/Git)
simply use the command "tx.exe pull -l &lt;lang&gt;" for &lt;lang&gt; you have to use the language code from transifex not the joomla language code style. (eg. en_GB, or nl, etc... see picture) (for Git-Shell may you have to use ".\tx.exe pull -l &lt;lang&gt;")

![transifex language tag](http://img811.imageshack.us/img811/8671/bildschirmfoto20130228u.png)

thats all and you're done...