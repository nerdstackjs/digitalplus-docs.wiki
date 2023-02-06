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
{
  "debug": false,
  "apiUrl": "https://eservicesapi.localtest.me/",
  "appInsights": "__appInsights__",
  "canSignDocument": "true",
  "enableLiveChat": "__enableLiveChat__",
  "enableOnlineBanking": "true",
  "enableOldCybersource": "true",
  "enableMTN": "true",
  "enableAirtel": "true",
  "enableZamtel": "true",
  "enableZambank": "__enableZambank__",
  "enableZicb": "__enableZicb__",
  "enableIzb": "__enableIzb__",
  "enableAtma": "__enableAtma__",
  "enableZanaco": "__enableZanaco__",
  "enableStanbic": "__enableStanbic__",
  "zicbUrl": "__zicbUrl__",
  "izbUrl": "__izbUrl__",
  "atmaUrl": "__atmaUrl__",
  "zambankUrl": "__zambankUrl__",
  "enablePrePaidAccount": "true",
  "dotGovPayment": "__dotGovPayment__",
  "stanbicUrl": "__stanbicUrl__"
}
```
## 3.2. ZIGS Web Config
In `C:\Workplace\ZIGS\src\Web\App_Data\Config`, open `appSettings.config` and edit the lines under `ESERVICES` (lines 75 and 76) as follows:


```
<-- ESERVICES -->
	<add key="DgsApiUrl" value="https://eservicesapi.localtest.me"/>
	<add key="EfilingSite" value="https://eservices.localtest.me"/>
```

_💡 Note that the line numbers in your file may differ as this is dependent on your text editor’s formatting._

## 3.3. Connection String
In `C:\Workplace\ZIGS\src\Web\App_Data\Config`, open `connectionString.config` and change the data source and user as follows:

```
<add connectionString="Data Source=SQL2016;Initial Catalog=ZambiaZIGS;User ID=sa;Password=zaq1!xsw2@;Max Pool Size=1575;" name="LocalSqlServer" providerName="System.Data.SqlClient"/>0
```