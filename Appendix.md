1. [Obstacles and Challenges](#challenges)
2. [User Manual](#usermanual)
3. [Presentation](#presentation)

## Obstacles and Challenges <a name="challgenges"></a>
* Receiving Task --> POST Requests die den Task triggern per Unique ID
* Plagiarism Checker API --> Proxy

## User Manual <a name="usermanual"></a>
In order to be able to run the process through to the end without errors, a few points must be taken into account. These points are explained in this subchapter.

**Running a Web Server**<br/>
Since PHP scripts are used in two specific situations, an environment that can interpret PHP code is required for their execution. For this reason, it must be ensured that a web server (hosted or locally operated) is used on which PHP is installed. The PHP files can then be stored on the web server and can be accessed/executed afterwards.  

**Modification PHP Script "index.php"**<br/>
To make sure that the data entered in the [Online Form](https://github.com/DigiBP/DigiBP_Sbrinz/wiki/5.-Technical-Implementation#onlineForm) is written correctly into the database, the PHP script "index.php" must contain your personal database credentials. In the PHP script, the following four self-explanatory variables must be adjusted.

    $servername = "SERVERNAME_OF_THE_DATABASE";
    $username = "USERNAME";
    $password = "PASSWORD";
    $dbname = "DATABASE_NAME";

The premise that the credentials can be entered in the file is therefore an already installed and working database.

**API Key "Spell Checker"**<br/>
The API used is not a free product, so a license must be purchased for its use. For the project we got a free, but limited student ApiKey from the API developers. This key provided us with a certain request volume. As soon as this volume is used up or expired, requests to the API can no longer be made and end with a response `Status: 403 Forbidden`. In this case you have to contact [languagetoolsplus](https://languagetoolplus.com/) and ask them for a new ApiKey. The current key is still stored in our Camunda BPMN [To Be Process Model](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/files/BPMN), but it is unclear how long it remains valid. 

**API Key "Plagiarism Checker"**<br/>
The API used is not a free product, so a license must be purchased for its use. However, we got a limited request volume for the project through registration. As soon as this volume is used up or expired, requests to the API can no longer be made and will end with a response `Status: 401 Unauthorized`. In this case, you need to create a new account by registering with a new e-mail address on the [web page](https://plagiarismsearch.com/plagiarism-api.html). The current key is still stored in the Camunda BPMN [To Be Process Model](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/files/BPMN), but due to the low volume it will expire soon.



Bei der verwendeten API handelt es sich nicht um ein gratis produkt, weshalb für deren benutzung eine kostenpflichtige Lizenz erworben werden muss. Für das Projekt haben wir jedoch durch die registrierung ein limitiertes Request-Volume erhalten. Sobald dieses aufgebraucht oder abgelaufen ist, können Anfragen auf die API nicht mehr durchgeführt werden und Enden mit einem response `Status: 401 Unauthorized`. In diesem Fall müssen sie einen neuen Account erstellen indem sie sich mit einer neuen e-mail adresse auf der [webseite](https://plagiarismsearch.com/plagiarism-api.html) registrieren. Der jetzige key ist im Camunda BPMN To Be Model hinterlegt, jedoch ist dieser aufgrund des niedrigen Volumens demnächst abgelaufen.


Im gegensatz zur ersten API wo die Credentials .... mitgegeben werden können, muss bei dieser API aufgrund eines anderen authorisierungsverfahrens (Basic Auth) das ... Base64 verschlüsselt werden.

Achtung, dies ist jedoch nur bei einem der beiden service tasks notwendig. (der der die direkte anfrage an die API macht). 

Bei 


**Modification PHP Script "plagiarism.php"**<br/>

$host = 'https://plagiarismsearch.com/api/v3/reports/create';
$username = 'USERNAME';
$password = 'KEY';


* Hosting
* Sobald ich meinen Proxy entferne, wird der Upload nicht funktionieren... ich habe euch die ... zur Verfügung gestellt.

## Presentation
* Link zu dem Video / zu der Präsi