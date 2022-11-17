## Introduction
The following documents process to try get the whids rules working using both version 1.7.0 and beta version 1.8.0 v8.

## Trying to use v1.8.0 beta8

When setting up the endpoint everything went fine. There were several other options to the menu added as well. 

![image](https://user-images.githubusercontent.com/61421800/202561414-0379c473-575a-4761-939f-03f3e029c979.png)

The config file was also expanded. It added many helpful settings. Specifically the ones for actions, dump settings, and reporting were not present in the stable version 

![image](https://user-images.githubusercontent.com/61421800/202561907-507a8512-5201-4693-97f8-0a321bfd22c5.png)

I also tested out the audit settings and they seemed to work! 

![image](https://user-images.githubusercontent.com/61421800/202562008-ce7de8d1-4693-4f62-905d-09c874cae308.png)

### File Audit notes

First create a folder to audit. For testing I created a folder on the desktop. 

![image](https://user-images.githubusercontent.com/61421800/202562794-0c425ad2-abc4-42ef-9dde-68fefabc09ae.png)

Right-click and select properties 

![image](https://user-images.githubusercontent.com/61421800/202562876-d230ed9d-857c-493d-b067-c779ddd7d8be.png)

Go to the Security Tab and select advanced 

![image](https://user-images.githubusercontent.com/61421800/202562931-c2ebc080-54ae-4475-b12a-00e508fcef6c.png)

Go the the auditing tab

![image](https://user-images.githubusercontent.com/61421800/202563000-69efc48b-db12-4132-83d2-82989a11f903.png)


For The principle select Users

![image](https://user-images.githubusercontent.com/61421800/202563157-b6f1c1b4-bbea-40ea-a24d-01cf2f0a22a9.png)

Select the Type can be success or success + failure, and leave the basic permission to be  modify, read & execute, list folder contents, read, and write 

![image](https://user-images.githubusercontent.com/61421800/202563353-3d9b6b78-5c2d-4203-9cc7-85b2d3360395.png)

Then click `apply` and `OK`

![image](https://user-images.githubusercontent.com/61421800/202563437-d08b1787-c5b0-48a7-a8da-d301146137d1.png)


Then go to the config file 

![image](https://user-images.githubusercontent.com/61421800/202562476-0d75bdbf-d437-4778-a938-39a808c5e03a.png)

Next scroll down to the where it says `[audit]`. enable audit policies, next make sure to specify the audit dirs. 

![image](https://user-images.githubusercontent.com/61421800/202562560-86c67374-5fba-4dee-9a81-0cf0de4da040.png)

![image](https://user-images.githubusercontent.com/61421800/202562685-45c5af51-c949-44dd-bd87-626759a6857e.png)

Go to the folder being monitored 

![image](https://user-images.githubusercontent.com/61421800/202563547-46869103-92f4-4266-a448-1de5ea01c59e.png)

create a new file 

![image](https://user-images.githubusercontent.com/61421800/202563603-c8dc2a3a-bed2-4104-8282-13b88739d3d6.png)

Add contents to the file 

![image](https://user-images.githubusercontent.com/61421800/202563696-8781e57c-6472-435e-8359-d855c6ed82a1.png)

Navigate to `C:\Program Files\Whids\Logs\Alerts`

![image](https://user-images.githubusercontent.com/61421800/202563898-d9ef080b-2b1b-41a9-8116-22c51d03ee38.png)

Open the alerts file. Scrolling to the bottom of the file will show an alert for the new file created. 

![image](https://user-images.githubusercontent.com/61421800/202564198-dc6c4f70-f69f-4357-967e-27b3688c8df4.png)

### Trying to connect to the manager 

Setting up the manger is slightly different than in the stable version. Notably is how endpoints and users are managed. 

There are many more options 

![image](https://user-images.githubusercontent.com/61421800/202564558-5f2cf87f-3895-4354-b04e-09f8d81131c7.png)

Also when the dump-config option is used it doesn't generate a endpoint uuid and key, and won't generate the admin key.

![image](https://user-images.githubusercontent.com/61421800/202564865-6c59d160-50b7-426a-8c47-2404d7776893.png)

Using the user option to create an admin user does work, and it will generate credentials 

![image](https://user-images.githubusercontent.com/61421800/202565080-eeeb3f22-fae8-41e8-b57b-fd97ce51d6ea.png)

But trying to access information with a curl commend doesn't work as the admin user created isn't part of the admin group 

![image](https://user-images.githubusercontent.com/61421800/202565420-a69f2eb4-4d60-480e-86f4-327fa51ffce5.png)

The beta seems to store more info in a database file 

![image](https://user-images.githubusercontent.com/61421800/202565676-f8276e66-41b7-4ceb-bcd9-91256a6ff440.png)

There's even a json file located in server.AdminAPIUser. However opening this file shows the same user that was created as the identifier is the same and the key is the same 

![image](https://user-images.githubusercontent.com/61421800/202566288-b37ae066-395a-4324-828d-fb8528a8c6d1.png)

There was a line for group. I tried to make it part of the admin group but it still said unauthorized. I also can't add an endpoint and don't know the format of how to do it. In the options there was something to generate a key. 

![image](https://user-images.githubusercontent.com/61421800/202567931-40712763-d5b8-4bb8-b46e-50e1524358c0.png)

However a uuid is not generated, and it doesn't specify where in the configuration file to put this key since there is no where in the config file that has a place already designated for the endpoint info. 

The only way of generating a uuid seems to be via the user command, but this also generates a user which isn't needed. Its also unclear if this is the way a uuid for a server is supposed to be generated. 


## Troubles with v 1.7.0 stable release

With the stable release its easy to connect and endpoint to a manager. However the issue is trying to get rules to work or verify how the rules function. I can download rules and have successfully done so in this [wiki page](https://github.com/ecrawford-0/Whids-Testing/wiki/Rules)


The rules are also shown to be loaded when checking the stats 

![image](https://user-images.githubusercontent.com/61421800/202570033-3db90ff8-1925-45eb-ba79-2b9f33413e0a.png)

Creating custom rules is also difficult. When trying to create a rules it says "Matches only apply on the fields located under the EventData section of Windows Events." But Looking at some of the rules they are referring to fields that aren't part of the Windows Events EventData. The following test rule was created to detect a whoami.

![image](https://user-images.githubusercontent.com/61421800/202572382-943bb647-9d54-40b7-a3c1-fba87d359d63.png)

However this rule does not appear to work even after it is added. It is also unclear what should happen if whids successfully detects something on the detection list. 