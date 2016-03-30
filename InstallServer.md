# Installing Ch1ckensCoop

![tsvn_logo.png](tsvn_logo.png)

<a href='Hidden comment: 
* You will need [http://tortoisesvn.net/downloads.html TortoiseSVN] to download, install, and update Ch1ckensCoop. Make sure that you install the version that is appropriate for your OS.

* After installing TortoiseSVN and rebooting your computer, create a folder (let"s call it AlienSwarmServer) on a drive that has at least 3 GB of free space.
'></a>

  * You will need [TortoiseSVN](http://tortoisesvn.net/downloads.html) and [SteamCMD](http://media.steampowered.com/installer/steamcmd.zip) to download, TortoiseSVN install, unzip steamcmd.zip and update Ch1ckensCoop. Make sure that you install the version that is appropriate for your OS.

  * After installing TortoiseSVN and rebooting your computer, create a folder (let's call it AlienSwarmServer) on a drive that has at least 3 GB of free space(for example: 'c:/alienswarmserver').

  * Right click on the folder and select "SVN Checkout".

  * Set the URL to http://ch1ckenscoop.googlecode.com/svn/server and click OK.

  * After the checkout is complete, click OK again.

<a href='Hidden comment: 
* Double click on the "Install Base Server" batch file.

* After HLDSUpdateTool has completed installing the base server, right click on the AlienSwarmServer folder and click "TortoiseSVN>Revert..."
'></a>

  * Double click steamcmd.exe in the unziped folder, SteamCMD will automatically update and enter you in to a Steam> prompt.

  * Type 'login <u><i>yoursteamuserid</i></u>' at the Steam>prompt. (for security reasons, you may create a new Steam account just for the installation)
  * Input <u><i>yoursteampassword</i></u> when password has prompted.

  * After successfully logged in, it will prompt to input 'steam guard code' which has sent to you by Steam, check your Steam email account to get the code.

  * Make sure the 'steam guard code' has input correctly, the 'license info...ok' will be prompted.

  * Type the following two commands at the Steam>prompt:
> > force\_install\_dir c:/alienswarmserver/<br><br>
<blockquote>app_update 635 validate</blockquote></li></ul>

  * Make sure downloading 100% completion with 'Success! App '635' fully installed.'
> > "If any assertion failed or error found, delete alienswarmserver  and steamcmd folders, create alienswarmserver folder and unzip steamcmd.zip again, restart from step 'Right click on the folder and select SVN Checkout' "
  * Type 'quit' to exit Steamcmd.

  * Right click on the AlienSwarmServer folder and click "TortoiseSVN>Revert..."

  * Tick the box for "Select all" and click OK.

  * Good job! You've installed the Ch1ckensCoop Alien Swarm Server and can now run it by double-clicking the "Start Server" batch file in your AlienSwarmServer folder.

# What's Next?

  * [Modifying Ch1ckensCoop](Changing_Settings)