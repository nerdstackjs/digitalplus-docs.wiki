Preliminary configurations after installing the main tools.

## 1.  Create Workplace Folder
After ensuring that everything under [what to install](https://github.com/nerdstackjs/digitalplus-docs/wiki/What-To-Install) is installed, create a folder in your C drive named Workplace. All paths in this documentation will be given in reference to this folder.

## 2. Configure IIS
Ensure that your Internet Information Services (IIS) Manager is running with all extensions and features enabled. You can easily open IIS manager by first opening Run using Windows Key + R and then typing inetmgr in the text input field.

![Internet Information Services (IIS) Manager features and extensions](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FxoqMbgTHykYtxkQrVfIM%2Fuploads%2FFSgGeGK6o3XLMXymuh7a%2FIIS%20Features.png?alt=media&token=22e533e6-c976-497b-ac8e-ea425724edac)

If your IIS manager is missing some features, open the Windows control panel and navigate to
    
      `Control Panel > Programs > Programs and Features > Turn Windows features on or off`

Locate Internet Information Services in the list that that pops up and tick all the boxes under it. Make sure to expand all the collapsible folders under IIS. Ticking only the root folder will not enable all the features.

_💡 Note: Set your default browser to Google Chrome or Microsoft Edge (based on Chromium)_


## 3. Log In
 Make sure you are logged in to [dev.azure.com](http://dev.azure.com/), Visual Studio, VS Code and Microsoft 365 using an authorised DotGov Solutions account. Ask your supervisor for the login details.

### 3.1. Visual Studio Routine
_💡 You are advised to learn how to use Git and the main Git commands._

After logging in to Visual Studio, ensure that you are always syncing with the correct branch. Your typical morning routine will be to stash your changes, pull the updates from the development branch `feature/develop` and synchronise. After that, you will need to compare your database schemas and publish to your local database server.

## 4. Add **sa** Logins
Open Microsoft SQL Server Management Studio (SSMS) and connect to the default database engine server. To the left, expand Security > Logins and check for the user `sa`. If said user exists, double click and change the user’s password to zaq1!xsw2@. If there is no sa user, right click on Logins and create a new login under the username `sa` and aforementioned password.

##5.0 Change Server Authentication
While in SSMS, right-click on the server name in the object explorer and go to Properties. Click on Security and change Server authentication to SQL Server and Windows Authentication and click OK.


##6.0 Create SQL Server AliasCreate an SQL2016 alias for logging into the default database engine SQL Server. First, open your SQL Server Configuration Manager and expand `SQL Native Client 11.0 Configuration`. Ensure all protocol are enabled under `Client Protocols`.

![SQL Server Configuration Manager](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FxoqMbgTHykYtxkQrVfIM%2Fuploads%2FhBHZkU9r5xFw8DCMgoon%2FSQL%20Server%20Config%20Manager.png?alt=media&token=c23846e3-3f89-43ae-b9b9-4dd9700e284a)

In addition, verify that all protocols are enabled for the 32bit configuration and for all servers under SQL Server Network Configuration.

Under `SQL Native Client 11.0 Configuration`, right-click on `Aliases` and create a new alias with the name SQL2016. Leave the port number blank, set the protocol to `TCP/IP` and type your default SQL server name in the Server field. For example, if the default SQL Server is AMARA\MSSQLSERVER01, the alias will look like this:

![SQL2016 Alias Properties](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FxoqMbgTHykYtxkQrVfIM%2Fuploads%2FObc8LlD9s6odXZMCTk9P%2FSQL2016%20Alias%20Properties.png?alt=media&token=a2505888-5d99-4043-a9c9-ec8dad96cc0b)

_💡 Note: You can find your default SQL Server name in SSMS._

After creating an alias, repeat the same steps under SQL Native Client 11.0 Configuration 32bit.

Next, open SSMS and try connect to the SQL server using the created alias. I.e. set the server name to SQL 2016, Authentication type to SQL Server Authentication and type in the sysadmin username and password.



