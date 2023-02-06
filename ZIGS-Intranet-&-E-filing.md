How to set up ZIGS intranet and the E-filing front end.

## 1. Clone ZIGS Folder
To setup the ZIGS intranet and the e-filing website (client front end), first clone the current version of ZIGS. To do this, open GIT CMD and change the directory to `C:\Workplace` using the command `cd C:\Workplace`. Alternatively, open the command line or terminal from the `C:\Workplace` folder. Next, type the following command:

    `git clone https://zambiazigs@dev.azure.com/zambiazigs/ZamServices/_git/ZIGS`

## 2. Copy DotGov Server Contents
Open the DotGovServer.7.0.137 folder and copy all the contents to `C:\Workplace\ZIGS\src\Web`.

## 3. Edit Settings and Configuration Files
You will need to edit several settings and configuration files.

###3.1 E-filing Settings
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
### 3.2. ZIGS Web Config
In `C:\Workplace\ZIGS\src\Web\App_Data\Config`, open `appSettings.config` and edit the lines under `ESERVICES` (lines 75 and 76) as follows:


```
<-- ESERVICES -->
	<add key="DgsApiUrl" value="https://eservicesapi.localtest.me"/>
	<add key="EfilingSite" value="https://eservices.localtest.me"/>
```

_💡 Note that the line numbers in your file may differ as this is dependent on your text editor’s formatting._

### 3.3. Connection String
In `C:\Workplace\ZIGS\src\Web\App_Data\Config`, open `connectionString.config` and change the data source and user as follows:

```
<add connectionString="Data Source=SQL2016;Initial Catalog=ZambiaZIGS;User ID=sa;Password=zaq1!xsw2@;Max Pool Size=1575;" name="LocalSqlServer" providerName="System.Data.SqlClient"/>
```

### 3.4. ZIGS WebApi Settings
In `C:\Workplace\ZIGS\src\API\Dgs.WebApi`, open `appSettings.config` and change the ZamPoint values for any services you’ll be working on. For example, if you are working on an MFL service, search for the MFL key edit the value to point to a local domain as follows:

```
<!-- MFL -->
	<add key="MFL_ZamPointUrl" value="https://zampointmfl.localtest.me"/>
```

_💡 Note: The naming convention for locally hosted websites is_ https://<sitename>.localtest.me

Make sure that the ZamPay gateway key value also points to the local service:

```
<!-- ZAMPAY -->
	<add key="ZamPayGetewayURL" value="https://zampayapi.localtest.me" />
```

## 4. Update Packages
After cloning the folder, navigate to `C:\Workplace\ZIGS\src` and open the solution file `ZIGS.sln` **in Visual Studio. From Visual Studio, navigate to Tools > NuGet Package Manager > Manage NuGet Packages for Solution. Make sure the package source is set to All. After the loading is complete, update all packages that appear under the Updates tab.

## 5. Build E-filing Front-end
Open `C:\Workplace\ZIGS\src\eFiling\apps\zam-e-filling` in VS Code and install the dependencies by typing npm install in a VS Code terminal. You can ignore any warnings that will be displayed during the installation process. Next, execute the command npm start. Lastly, after the previous command has been executed, type npm run build.

## 6. Build API.sln
Open API.sln in `C:\Workplace\ZIGS\src\API` and build the solution.

## 7. Restore ZambiaZIGS Database
Open Microsoft SQL Server Management Studio (SSMS) and login using the SQL2016 alias. Create a new database under the name `ZambiaZIGS`. Restore the database contents from a backup. Contact your supervisor for a copy of the backup.

## 8. Create Local Websites

**E-filing Website**
Open IIS and add a new website with the following configuration:

* Site name: `eservices.localtest.me`
* Physical Path: `C:\Workplace\ZIGS\src\eFiling\dist\apps\zam-e-filling`
* Binding Type, IP address and Port: https, All Unassigned, 443
* Host name: eservices.localtest.me
* SSL Certificate: IIS Express Development Certificate

![Eservices website config in IIS Manager](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FxoqMbgTHykYtxkQrVfIM%2Fuploads%2FnDbAhFfxFiBTkluZw96e%2FIIS%20Website%20Config.png?alt=media&token=bfae41d4-e181-4077-bd8b-d50a2fc3d387)

**E-services API**
Add another website with the following configuration:

* Site name: eservicesapi.localtest.me
* Physical Path: C:\Workplace\ZIGS\src\API\Dgs.WebApi
* Host name: eservicesapi.localtest.me

For the rest of the fields, refer to the configuration of `eservices.localtest.me.`
Finally, add an application to eservices.localtest.me with the following settings:

* Alias: api
* Application pool: eservicesapi.localtest.me (select it from the list)
* Physical path: C:\Workplace\ZIGS\src\API\Dgs.WebApi

**ZIGS Local**
Similar to `eservices.localtest.me`, add a new website with the following configuration:

* Site name: `zigs.localtest.me`
* Physical Path: `C:\Workplace\ZIGS\src\Web`
* Host name: `zigs.localtest.me`