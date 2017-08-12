# Internationalization of Cacti and its Plugins

If you wish to help with the development of translations of Cacti from English to other languages, here is your one source for starting and completing this activity.  There are several steps, but if you follow them closely, you have a chance to change the world and add to the Cacti community.

Here are the steps you need to follow.
***
1. In Cacti's base directory, there is a directory called 'locales'.  Inside of that directory, you will find a shell script called 'update-pot.sh'.  If you run this script, a special file called a pot file will be created.  It will be located in the 'po' directory.  
2. If when you run the 'update-pot.sh' script you receive warnings about "\r" being included in some files, simply run dos2unix on those files, and rerun the script.
3. Download a PO Editor.  If using Windows, a good solution would be PO Edit.  You can download it from [PO Edit Pro](https://poedit.net/pro).  If you donate approximately $20 USD to the author, he enables other features to allow auto-translation of several phrases using multiple online translation databases to save you time.
4. Once PO Edit is installed, open it, and select File -> New from POT/PO file, and select the cacti.pot file.  When you click 'Open', it will ask you for what language you are translating to.  Cacti uses the dual syntax of Language (Country).  So, for French, you would select 'French (France)'.
5. Once you have done that, you can start your translation.  You will select each phrase one at a time, and enter in the translation in your language.
6. You should save your work often.  
***
The PO Editor will create both a PO and MO file every time you save the file.  The final name of the file will have to be changed to Cacti's standard naming.  For example, PO Edit saves the file from the example above.  fr_FR.po, but Cacti will need these files name in their long format of 'french_france.po' and 'french_france.mo'.

Once you have completed your translation, you will need to open a pull request in GitHub including your final PO and MO files.  Please ensure that in the PO file that you assign copyright to the Cacti Group.  You will find that information in the header of the PO file.
***
We can only accept translations for people who are willing to turn over their rights to the work to The Cacti Group, though you will be recognized as it's original author.

You can repeat this process for every Cacti Group supported plugin.  Right now, all of our plugins include a 'locales' directory with the 'update-pot.sh' file included.

It's really just that easy, and we certainly appreciate your support.

The Cacti Group
