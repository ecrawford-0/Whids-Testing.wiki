## Introduction

The following will walk-through how to install Whids. Whids can be installed as a stand-alone or with a manager. For the most to be made out of WHIDS it is recommended to also install the manager.

- [Standalone installation](https://github.com/ecrawford-0/Whids-Testing/wiki/#standalone-installation) 
  - [Prerequisites](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#prerequisites)
    - [Install sysmon](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#install-sysmon)
    - [Enable Powershell module logging](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#enable-powershell-module-logging)
    - [Enable Audit Security System Extension](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#enable-audit-security-system-extension)
    - [Enable File System Audit](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#enable-file-system-audit)
   - [Install WHIDS](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#install-whids)
- [Install Manager on Windows](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#install-manager-on-windows)
  - [Connect endpoint to manager](https://github.com/ecrawford-0/Whids-Testing/wiki/Installation/#connecting-endpoints-to-manager) 
## Standalone installation
### Prerequisites

### Install sysmon 
First [sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) needs to be installed onto the system. Extract the zip file

![image](https://user-images.githubusercontent.com/61421800/199362489-7526da5e-e5bd-4cce-b231-35480f394e9d.png)

Next open an administrator terminal, navigate to the location where Sysmon was download. Run the following command to install sysmon
```
sysmon64 -i
``` 
A popup will appear of terms and services, click agree and sysmon will finish installing and start running.

![image](https://user-images.githubusercontent.com/61421800/199626924-b48e49d4-3096-4cf8-93e2-155d78576797.png)


Make sure to keep note of the directory sysmon is located in it will be used later.


### Enable Powershell module logging 
Next enable Powershell module logging. In the search bar start typing `local group` and select the option to `edit group policy`

![image](https://user-images.githubusercontent.com/61421800/199621647-dcd01597-f153-4b63-ad89-087a140b5bc3.png)

Next Select `Computer Configurations\Administrative Templates\Windows Components`


![image](https://user-images.githubusercontent.com/61421800/199621902-5a27b6ed-4e9b-43b1-b9b4-b37cbddb3b58.png)

Scroll to the section where it says Windows PowerShell

![image](https://user-images.githubusercontent.com/61421800/199621954-321b42a8-5f0d-45a3-81a4-2c1ee83f39a8.png)

Edit the policy labeled Turn on Module Logging, set the option to enabled. 

![image](https://user-images.githubusercontent.com/61421800/199622312-9f487822-dfff-43f8-a179-de44d8852645.png)


In the options box select Show, simply add a `*` to monitor every powershell module and click ok 

![image](https://user-images.githubusercontent.com/61421800/199622378-d5cb84e5-6d2f-4604-ac03-4f0eae822636.png)

Finally click Apply and then OK, the Turn on Module Logging state should be enabled.

![image](https://user-images.githubusercontent.com/61421800/199622423-7cf1cbb5-b0dc-4014-b9fe-c71c9e7021fa.png)

### Enable Audit Security System Extension 

Next enable Audit Security System Extension to do so go back to the local group policy editor. Go to `Computer Configuration\Windows Settings\Security Settings\Advanced Audit Policy Configuration\System Auditing Policies\System` and select `Audit Security System Extension`

![image](https://user-images.githubusercontent.com/61421800/199623778-74f32595-6de6-4986-9e83-2f9fc69e18d6.png)

Check off all the checkboxes to audit both success and failure events.

![image](https://user-images.githubusercontent.com/61421800/199624727-2dce3593-5107-4479-9966-4ef27fa5fc04.png)

### Enable File System Audit
Go back to the local group policy editor. Go to `Computer Configuration\Windows Settings\Security Settings\Advanced Audit Policy Configuration\System Audit Policies\Object Access\` select `Audit File System`

![image](https://user-images.githubusercontent.com/61421800/199624484-c01a66bc-88ff-4c55-8d05-fa0e6a565532.png)

Again check off every box, and click apply and OK 

![image](https://user-images.githubusercontent.com/61421800/199624620-2f34f38d-8d24-4e20-9ea4-5b78edd28da2.png)

To apply the file system audit select any folder. In this case a new folder called `Test` located under `C:\` was created

![image](https://user-images.githubusercontent.com/61421800/199625229-5ac0ad04-7e85-4ec0-ad14-a4f6cf51fce3.png)


Right-click and select Properties. Go to Security  

![image](https://user-images.githubusercontent.com/61421800/199625275-f98e18e7-b43a-4127-a97d-cc63c030ab72.png)

Select advanced, and go over to auditing, and click continue 

![image](https://user-images.githubusercontent.com/61421800/199625342-442b0e51-e41f-46f2-8ca9-b12ffe5c13ce.png)
 

Click Add, click `Select a principle`, enter the user or group that will be logged. In this case all Users will be logged


![image](https://user-images.githubusercontent.com/61421800/199625535-35884646-c12c-4f68-92c2-c89838b75f71.png)

For type change it from Success to All 

![image](https://user-images.githubusercontent.com/61421800/199625712-dae0ca2d-218f-4470-b0b9-221f90b0ea16.png)

   
Click apply and OK to all the menus


Run the following command to update the group policy 
```
gpupdate /force 
```
![image](https://user-images.githubusercontent.com/61421800/199622715-e287c60d-eec2-4b29-bce0-3b1975e45f51.png)


## Install WHIDS 

Download and extract the [latest version of WHIDS](https://github.com/0xrawsec/whids/releases) For this example v1.7.0 was installed. 

![image](https://user-images.githubusercontent.com/61421800/199626156-7a4bdab9-123d-4ce9-a23b-5754041ccd3d.png)

Navigate to `whids-v1.7.0-release-bundle\whids\windows`

![image](https://user-images.githubusercontent.com/61421800/199626211-fa67d6f9-7682-44d8-9df9-5ab35eda578f.png)

Run the manage.bat file as an administrative user. A terminal will pop up with a menu to install simply type `i`


![image](https://user-images.githubusercontent.com/61421800/199626391-6fbf2be1-4958-4816-8389-d73d847626bb.png)

Select `Y` to the prompts to import detection rules and to start services.  

![image](https://user-images.githubusercontent.com/61421800/199627145-ab0eef12-6ec4-4816-85c0-2e62b4b21982.png)


By default the Whids logs are located in `C:\Program Files\Whids\Logs` and the alerts are located in `C:\Program Files\Whids\Logs\Alerts`


## Install manager on windows 

First install the [whids release bundle](https://github.com/0xrawsec/whids/releases/tag/v1.7.0), in this case v1.70 was the most up to date release. Extract the package and navigate to . For a windows machine navigate to `/whids-v1.7.0-release-bundle/whids-man/windows` Next create the a folder called `data`

![image](https://user-images.githubusercontent.com/61421800/200445474-b8607c0d-cf85-49e0-a08e-bc81a0a314af.png)

Inside the data folder create 3 folders called containers, dumps, and logs

![image](https://user-images.githubusercontent.com/61421800/200445547-59e145e6-d44f-4a7a-b099-9da0bb8c8bce.png)
 
next run the Whids-man executable from an administrator terminal with the `-h` flag to see the options. For 64-bit systems use the `whids-man-v1.7.0-amd64.exe`. For 32-bit systems use the `whids-man-v1.7.0-386.exe`

![image](https://user-images.githubusercontent.com/61421800/200446126-cd9de1e6-5e8f-44e5-bed8-8f1d5625d751.png)

Next generate a basic configuration file with the following command 
```
whids-man-v1.7.0-amd64.exe --dump-config > config.toml
```
![image](https://user-images.githubusercontent.com/61421800/200446528-79651bd6-243f-4034-aa81-336a22380832.png)

Under the [admin-api] settings and [endpoint-api] set the ip address to be the ip address of the machine and save the file.

![image](https://user-images.githubusercontent.com/61421800/200447801-1badb0d6-73ba-461f-8a07-4824b51069f9.png)

![image](https://user-images.githubusercontent.com/61421800/200447834-d65764b4-98ed-436e-bbde-1d227ce47757.png)


Next run the executable again, but also input the name of the config file. In this case it should be config.toml
```
whids-man-v1.7.0-amd64.exe config.toml
```
If everything worked then the HTTP server is started 
![image](https://user-images.githubusercontent.com/61421800/200448147-0ddf7961-9f65-48e8-acf3-07d2e2e24d27.png)

To verify the server is reachable open another terminal. There is no gui for WHIDS and instead to access the manager everything is done via REST api calls. To get the stats of the EDR manager follow this syntax

```
curl -skH "Api-key: [ENTER THE WHOLE API KEY NAME HERE]" "http://192.168.10.20:1520/stats"
```
A few things to note:

- Make sure to curl the hostname/ip, port, and admin-api.users key as defined from the config file
- If you receive a 404 error double check you are curling the correct hostname/ip and port as if either is incorrect it will result in a 404 error.

![image](https://user-images.githubusercontent.com/61421800/200467181-5dbdd346-68b8-4983-ad77-869358a37960.png)

## Connecting Endpoints to manager 

Go to the configuration file on the manager and scroll to where it says `[[endpoint-api.endpoints]]` copy over the uuid and key 

![image](https://user-images.githubusercontent.com/61421800/200467225-98deaa51-9b8c-46c3-8088-d01ebed06792.png)

Then go to the corresponding endpoint to be added. Open the config file and scroll down to the `[forwarder.]` section. 
First change it so 
```
local = false 
```
For the `[forwarder.manger]` settings change it so they match the configuration on the manager. Make sure to copy the endpoint uuid, and key over. 

![image](https://user-images.githubusercontent.com/61421800/200467336-d08ff248-0694-4451-833a-fb6a4fe3ef3c.png)

After changes are made save the file, then open an administrative terminal and run the `manage.bat` file. Select the `up` option to apply changes 

![image](https://user-images.githubusercontent.com/61421800/200466651-0eb382ca-2ec9-4764-a5fb-d64b5f93b30a.png)

Back on the manager machine there should be constant logs from the endpoint 

![image](https://user-images.githubusercontent.com/61421800/200466873-6a7a6417-e39e-4708-a844-83e21e720a0e.png)

Checking the endpoints should also reflect the new endpoint and relevant information

![image](https://user-images.githubusercontent.com/61421800/200467044-6e9a9327-4f31-4b46-91cf-b53fd6605b4e.png)

