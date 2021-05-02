This page is aimed at Dedicated Server setups. If you find any information in this wiki/documentation which requires correction or updating, please leave a comment, contact one of the contributors, or leave a message on the [SRS discord](https://discord.com/channels/298054423656005632/473947464349646848).

# Contents
* [SRS Server Installation]()
* [Configuration]()
* [Methods of Starting SR-Server](https://github.com/ciribob/DCS-SimpleRadioStandalone/wiki/SRS-Server-(WIP)#methods-of-starting-sr-server)
* [Automatic Updating]()

## Methods of Starting SR-Server

In this section we will cover two methods of initialization for SR-Server.

### PowerShell Initialization Methods (Single Instance)
PowerShell stores data in variables, variables are identifiable by the preceeding '$'. 

**$srsDIR** variable is the location of your SRS installation.

**$srsEXE** variable uses the $srsDIR variable and adds \SR-Server.exe to signify the executable for the SRS Server.

_**start-process**_ is the PowerShell command that will execute SR-Server.exe and start your SRS Server. This command needs to know where the executable is ($srsEXE) and where the program will be working ($srsDIR)

Create a File called Start_SRS.ps1, open the file in your code / text file editor of choice. Copy the Code snippet below into the file. 
```powershell
$srsDIR = "<INSERT YOUR SRS INSTALL FOLDER HERE>"
$srsEXE = "$srsdir\SR-Server.exe"
start-process $srsexe -WorkingDirectory $srsDIR
```
***
### PowerShell Initialization Methods (Mutli-Instance)
In addition to the Single Instance Variables, Multi-Instance deployments need some additional variables. 

**$srsCONFIGFile** variable is the location of configuration file for this instance of SR-Server you are trying to run. e.g. **$srsCONFIGFile= "server02.cfg"**

**$srsARGS** variable is a set of arguments thrown to the start-process command, this is to call out the '-cfg=<path to config file>' argument.

_**start-process**_ is the PowerShell command that will execute SR-Server.exe and start your SRS Server. This command needs to know where the executable is ($srsEXE) and where the program will be working ($srsDIR)

Create a File called Start_SRS.ps1, open the file in your code / text file editor of choice. Copy the Code snippet below into the file. 
```powershell
$srsDIR = "<INSERT YOUR SRS INSTALL FOLDER HERE>"
$srsCONFIGFile= "<insert your config file name here>"
$srsARGS= "-cfg=`"$SRS_Config`""
$srsEXE = "$srsdir\SR-Server.exe"
start-process $srsexe -ArgumentList $srsARGS -WorkingDirectory $srsdir
```
***







