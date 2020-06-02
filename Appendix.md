1. [Presentation](#presentation)
2. [User Manual](#usermanual)
3. [Issue: Google in combination with Integromat](#issue)

## Presentation
The presentation of our product can be found as video under the following [link](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/presentation). Since it cannot be rendered within GitHub due to its size, it must be downloaded to watch it.

## User Manual <a name="usermanual"></a>
In order to be able to run the process through to the end without errors, a few points must be taken into account. These points are explained in this subchapter.

**Running a Web Server**<br/>
Since PHP scripts are used in two specific situations, an environment that can interpret PHP code is required for their execution. For this reason, it must be ensured that a web server (hosted or locally operated) is used on which PHP is installed. The PHP files can then be stored on the web server and can be accessed/executed afterwards.  

**Modification PHP Script "index.php"**<br/>
To make sure that the data entered in the [Online Form](https://github.com/DigiBP/DigiBP_Sbrinz/wiki/5.-Technical-Implementation#onlineForm) is written correctly into the database, the PHP script "index.php" must contain your personal database credentials. In the PHP script, the following four self-explanatory variables must be adjusted.

    $servername = "SERVERNAME_OF_THE_DATABASE";
    $username = "USERNAME_OF_THE_DB_USER";
    $password = "PASSWORD_OF_THE_DB_USER";
    $dbname = "DATABASE_NAME";

The premise that the credentials can be entered in the file is therefore an already installed and working database.

**API Key "Spell Checker"**<br/>
The API used is not a free product, so a license must be purchased for its use. For the project we got a free, but limited student ApiKey from the API developers. This key provided us with a certain request volume. As soon as this volume is used up or expired, requests to the API can no longer be made and end with a response `Status: 403 Forbidden`. In this case you have to contact [LanguageTooler GmbH](https://languagetoolplus.com/) and ask them for a new ApiKey. The current key is still stored in our Camunda BPMN [To Be Process Model](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/files/BPMN), but it is unclear how long it remains valid. 

**API Key "Plagiarism Checker"**<br/>
The API used is not a free product, so a license must be purchased for its use. However, we got a limited request volume for the project through registration. As soon as this volume is used up or expired, requests to the API can no longer be made and will end with a response `Status: 401 Unauthorized`. In this case, you need to create a new account by registering with a new e-mail address on the [web page](https://plagiarismsearch.com/plagiarism-api.html). The current key is still stored in the Camunda BPMN [To Be Process Model](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/files/BPMN), but due to the low volume it will expire soon.

In contrast to the spell checker API where the credentials (username and ApiKey) can be included in the URL, this API requires, due to a different authorization type (Basic Auth), the credentials to be encrypted with Base64 and stored as header in Camunda as follows.

| Key | Value |
|:-----|:-------|
|Authorization| Basic _\<base64 encrypted credentials\>_|

⚠️ **Please note** that in Camunda, in one of the two service tasks, the credentials of the plagiarism checker API were specified, and in the other the credentials of our personal web server. The reason for this is that our web server on which the proxy PHP script is stored is also protected by Basic Auth. So to request the PHP script we had to provide these credentials. That means for you, it depends on your web server configuration, if you have to specify an authorization in the header of the correspondent service task or not.  

**Modification PHP Script "plagiarism.php"**<br/>
To ensure that the PHP script can be queried without errors, the following two variables must be adjusted.

    $username = 'USERNAME';
    $password = 'APIKEY';

As username and password you enter the credentials, which will be displayed by the API provider after login on the web page. The following screenshot illustrates this.

![API credentials](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/API_credentials.png)

In contrast to Camunda, the credentials of the plagiarism checker API are specified in the "plagiarism.php" file as plain text. 

## Issue: Google in combination with Integromat <a name="issue"></a>
Due to the incoming information that problems have recently occurred when using Google Services (Gmail or Google Drive) in connection with Integormat, we have checked this for ourselves. At the time of our check, 02.06.2020 about 23:00, the systems were working without problems as the following screenshots show.

![Check Dialogflow](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Service_Check_1.png)

![Check Integromat](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Service_Check_2.png)

![Check GMail](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Service_Check_3.png)

We did not make any more checks after that. We can therefore say that up to this point everything has worked perfectly.