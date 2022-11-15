## Introduction
WHIDS utilizes gene rules.

## Installing pre-made rules on the WHIDS manager
On the WHIDS manager by default the gene rules are not installed. In the config file it will specify the location of the gene rule directory 

![image](https://user-images.githubusercontent.com/61421800/201795500-5cda1f4b-b25e-4223-ab30-471bb698f165.png)

If the rules folder does not exist yet make sure to create it. 

![image](https://user-images.githubusercontent.com/61421800/201795667-a3e3996c-f4b7-44c3-ac36-93a2b6ccd1a1.png)

Next download the compiled rules from the gene-rules github

```
curl https://raw.githubusercontent.com/0xrawsec/gene-rules/master/compiled.gen -o compiled.gen
```


After the rules have been downloaded make sure to re-run the whids manager. Note that some rules will not be run since there are no containers specified

![image](https://user-images.githubusercontent.com/61421800/201800777-69e69bed-e3bb-4fde-b837-285ff4ddec1b.png)

Run the following command to check how many rules are applied. In this case 134 rules are loaded 

```
curl -skH "Api-key: APIKEYHERE" "http://192.168.10.20:1520/stats"
```

![image](https://user-images.githubusercontent.com/61421800/201801146-98833d26-872e-4d81-9ed0-05dcfbf7e23c.png)

## Creating custom rules



