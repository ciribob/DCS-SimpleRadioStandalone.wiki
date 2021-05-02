This page is aimed at Dedicated Server setups. If you find any information in this wiki/documentation which requires correction or updating, please leave a comment, contact one of the contributors, or leave a message on the [SRS discord](https://discord.com/channels/298054423656005632/473947464349646848).

# Contents
* [SRS Server Installation]()
* [Configuration]()
* [Methods of Starting SR-Server](https://github.com/ciribob/DCS-SimpleRadioStandalone/wiki/SRS-Server-(WIP)#methods-of-starting-sr-server)
* [Automatic Updating]()




## Methods of Starting SR-Server

In this section we will cover two methods of initialization for SR-Server. The first is PowerShell and the second is a Command Prompt.

### PowerShell Initialization Methods
Create a File called Start_SRS.ps1, open the file in your code / text file editor of choice. Copy the Code snippet below into the file.

`$srsdir = "<INSERT YOUR SRS INSTALL FOLDER HERE"`

`$srsEXE = "$srsdir\SR-Server.exe"`

`start-process $srsexe -WorkingDirectory $srsdir`









