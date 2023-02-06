How to set up ZIGS intranet and the E-filing front end.

## 1. Clone ZIGS Folder
To setup the ZIGS intranet and the e-filing website (client front end), first clone the current version of ZIGS. To do this, open GIT CMD and change the directory to `C:\Workplace` using the command `cd C:\Workplace`. Alternatively, open the command line or terminal from the `C:\Workplace` folder. Next, type the following command:

    `git clone https://zambiazigs@dev.azure.com/zambiazigs/ZamServices/_git/ZIGS`

## 2. Copy DotGov Server Contents
Open the DotGovServer.7.0.137 folder and copy all the contents to `C:\Workplace\ZIGS\src\Web`.

## 3. Edit Settings and Configuration Files
You will need to edit several settings and configuration files.

###3.1 3.1. E-filing Settings
In `C:\Workplace\ZIGS\src\eFiling\apps\zam-e-filling\src\assets`, open `appsettings.json` and edit it as follows:

```
function test() {
  console.log("notice the blank line before this function?");
}
```
## 3.2. ZIGS Web Config
In `C:\Workplace\ZIGS\src\Web\App_Data\Config`, open `appSettings.config` and edit the lines under `ESERVICES` (lines 75 and 76) as follows:


`<-- ESERVICES -->
	<add key="DgsApiUrl" value="https://eservicesapi.localtest.me"/>
	<add key="EfilingSite" value="https://eservices.localtest.me"/>`

_💡 Note that the line numbers in your file may differ as this is dependent on your text editor’s formatting._