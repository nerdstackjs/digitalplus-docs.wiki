How to set up the ZamPay API and service.

🚨 Make sure everything under [What To Install](https://github.com/nerdstackjs/digitalplus-docs/wiki/What-To-Install) is installed before proceeding.

## Copy ZamPay Folder
Get a copy of the ZamPay folder from your supervisor and copy it to `C:\Workplace`.

## App Settings
Navigate to `C:\Workplace\ZamPay\ZamPay_API\PayService` and copy and paste `appsettings.Development.json` in the same folder. Rename the copy to `appsettings.Development.dgz.json`, open it and verify that the following variables are set as shown:

```
{ "DebugMode": "true",
  "AllowedHosts": "*",
  "Environment": "-1",
  "HostUI": "https://zpay.localtest.me",
...
```

Also ensure that all occurrences of `eservices`, `zampay` and `zampayapi` links point to their `localtest` counterparts. For example, the link `https://eservices.dotgov.uk` should be replaced with `https://eservices.localtest.me`.

## Copy baseapi Package
Get a copy of the baseapi package folder from your supervisor and copy it to `C:\Users\[username]\.nuget\packages`. Sometimes, NuGet package manager fails to find this package online, which causes Visual Studio to throw errors upon attempting to publish a solution.

## Publish PayService Solution
Open `PayService.sln` in Visual Studio and update any packages pending updates. Navigate to the directory `C:\Workplace\ZamPay\ZamPay_API\Published`. If the Published folder does not exist, create it. Else, clear its contents. Next, in Visual Studio, publish the `PayService` solution item under the following settings:

```
Target location: `C:\Workplace\ZamPay\ZamPay_API\Published`
Delete existing files: true
Configuration: Debug
Target Framework: net5.0
Deployment Mode: Self-contained
Target Runtime: win-x64 (if your system is 64-bit)
```
## Create Local Websites
Open IIS and add a new website with the following configuration:

* Site name: `zampayapi.localtest.me`
* Physical Path: * `C:\Workplace\ZamPay\ZamPay_API\Published`
* Binding Type, IP address and Port:` https`, `All Unassigned`, `443`
* Host name:*  zampayapi.localtest.me
* SSL Certificate: `IIS Express Development Certificate`

