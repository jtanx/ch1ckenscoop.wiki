# Installing Ch1ckensCoop

  * Download [SteamCMD](http://media.steampowered.com/installer/steamcmd.zip). This is necessary to obtain the base Alien Swarm server image.
  * Unzip steamcmd.zip to its own folder and double click on `steamcmd.exe`.
  * At the prompt, type `login *yoursteamuserid*` and press enter.
  * Enter your password at the next prompt and press enter.
  * It is likely to prompt for your Steam Guard Code - check your email associated with your Steam account and enter this code.
  * Make sure the code has been accepted -  it will show `license info...ok`
  * Execute the two following commands at the `Steam>` prompt:
      
    ~~~~~
    force_install_dir c:/path/to/where/you/would/like/the/alien/swarm/server
    app_update 635 validate
    ~~~~~

  * Wait for 100% download completion - it should say `Success! App '635' fully installed.`
  * Type 'quit' to exit Steamcmd.

<!-- Git conversion TBA
  * Right click on the AlienSwarmServer folder and click "TortoiseSVN>Revert..."
  * Tick the box for "Select all" and click OK.
-->


  * Good job! You've installed the Ch1ckensCoop Alien Swarm Server and can now run it by double-clicking the "Start Server" batch file in your AlienSwarmServer folder.

# What's Next?

  * [Modifying Ch1ckensCoop](Changing_Settings)