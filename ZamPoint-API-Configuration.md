How to setup ZamPoint for your services

## 1. Clone Zampoint Folder

To setup the Zampoint API , you should start by creating a ' ZamPoint ' folder  in the root of the workplace  folder `C:\Workplace `. Then clone the ZamPoint you're trying to configure (e.g ZampointMFL) into the ZamPoint folder. To do this, open GIT CMD and change the directory to `C:\Workplace\ZamPoin`t using the command `cd C:\Workplace\ZamPoint`. Alternatively, open the command line or terminal from the `C:\Workplace\Zampoint` folder. Next, type the following command:  

```
git clone https://zambiazigs@dev.azure.com/zambiazigs/ZamPoint/_git/ZamPointMFL
```

## 2.Edit App Settings

Navigate , for example, to `C:\Workplace\ZamPoint\ZamPointMFL\ZamPointMFL` and copy  `appsettings.Development.json` and paste in the same folder. Then rename the copy to `appsettings.Development.dgz.json`, open it and verify that the following variables are set as shown:

```
{
  "ZamServicesApiUrl": "https://eservicesapi.localtest.me",
  "OfficeUrl": "https://zamoffice.azurewebsites.net",
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=DESKTOP-V07FVPS;Initial Catalog=ZambiaMFL;User ID=sa;Password=zaq1!xsw2@",
    "DbProviderName": "System.Data.SqlClient"
  },
  "ApplicationInsights": {
    "InstrumentationKey": ""
  },
  "Api": {
    "Title": "MFL ZamPoint",
    "Version": "v1.0.0.1",
    "Description": "DotNetService for Office",
    "Contact": {
      "Name": "Office@dotgovsolutions.net",
      "Email": "Office@dotgovsolutions.net"
    },
    "ApplicationId": "9980AB15-FE67-40BE-9967-6F8A944AFC40",
    "LocalCounrtyId": 0
  },
  "ShowErrorContext": true,
  "Serilog": {
    "Using": [
      "BaseApi",
      "Serilog.Sinks.File",
      "Serilog.Sinks.Stackify"
    ],
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "Microsoft": "Information",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "ColoredConsole"
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs\\srsApi.json",
          "formatter": "Serilog.Formatting.Json.JsonFormatter, Serilog",
          "rollingInterval": "Hour",
          "fileSizeLimitBytes": null,
          "rollOnFileSizeLimit": true
        }
      },
      {
        "Name": "Stackify"
      }
    ],
    "Enrich": [
      "FromLogContext",
      "WithMachineName",
      "WithThreadId"
    ]
  },
  "ZamNotify": {
    "StartNotificationService": false,
    "Url": "https://zamnotify.kubetest.dotgov.md/Notification/Send",
    "Username": "ZamNotifyUser",
    "UserPassword": "userPassword"
  }
}

```

Also ensure that all occurrences of `eservices`, `zampay `and `zampayapi` links point to their localtest counterparts. For example, the link `https://eservices.dotgov.uk` should be replaced with `https://eservices.localtest.me`.

## 3. Copy Base API packages
Get a copy of the baseapi package folder from your supervisor and copy it to `C:\Users\[username]\.nuget\packages`. Sometimes, NuGet package manager fails to find this package online, which causes Visual Studio to throw errors upon attempting to publish a solution.

## 4. Publish ZamPoint Solution
Open `ZamPointMFL.sln` in Visual Studio and update any packages pending updates. Navigate to the directory `C:\Workplace\ZamPay\ZamPay_API\Published`. If the Published folder does not exist, create it. Else, clear its contents. Next, in Visual Studio, publish the `ZamPointMFL` solution item under the following settings:

```
Target location: C:\Workplace\ZamPoint\ZamPointMFL\Published
Delete existing files: true
Configuration: Debug
Target Framework: net5.0
Deployment Mode: Self-contained
Target Runtime: win-x64 (if your system is 64-bit)
```

## 5. Create Local Websites
Open IIS and add a new website with the following configuration:

Site name: `zampointmfl.localtest.me`
Physical Path: `C:\Workplace\ZamPoint\ZamPointMFL\Published`
Binding Type, IP address and Port: `https`, `All Unassigned`, `443`
Host name: `zampointmfl.localtest.me`
SSL Certificate: `IIS Express Development Certificate`


