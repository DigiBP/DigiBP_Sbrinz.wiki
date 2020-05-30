1. [Obstacles and Challenges](#challenges)
2. [User Manual](#usermanual)
3. [Presentation](#presentation)

## Obstacles and Challenges <a name="challgenges"></a>
* Receiving Task --> POST Requests die den Task triggern per Unique ID
* Plagiarism Checker API --> Proxy

## User Manual <a name="usermanual"></a>
In order to be able to run the process through to the end without errors, a few points must be taken into account. These points are explained in this subchapter.

**Running a Web Server**
Since PHP scripts are used in two specific situations, an environment that can interpret PHP code is required for their execution. For this reason, it must be ensured that a web server (hosted or locally operated) is used on which PHP is installed. The PHP files can then be stored on the web server and can be accessed/executed afterwards.  

**Modification PHP Script "index.php"**
To make sure that the data entered in the [Online Form](https://github.com/DigiBP/DigiBP_Sbrinz/wiki/5.-Technical-Implementation#onlineForm) is written correctly into the database, the PHP script "index.php" must contain your personal database credentials. In the PHP script, the following four self-explanatory variables must be adjusted.

    $servername = "SERVERNAME_OF_THE_DATABASE";
    $username = "USERNAME";
    $password = "PASSWORD";
    $dbname = "DATABASE_NAME";

The premise that the credentials can be entered in the file is therefore an already installed and working database.

**API Key "Spell Checker"**
The API used is not a free product, so a license must be purchased for its use. For the project we received a free-of-charge, but limited student ApiKey from the API developers. This key provided us with a certain request volume. As soon as this volume is used up, requests to the API can no longer be made and end with a response `Status: 403 Forbidden`. In this case you have to contact [languagetoolsplus](https://languagetoolplus.com/) and ask them for a new ApiKey. The current key is still stored in our Camunda BPMN [To Be Model](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/files/BPMN), but it is unclear how long the ApiKey remains valid. 


Bei der verwendeten API handelt es sich nicht um ein gratis produkt, weshalb für deren benutzung eine kostenpflichtige Lizenz erworben werden muss. Für das Projekt erhielten wir jedoch von den Entiwcklern einen kostenlosen, aber limitierten Studenten-Key. Uns wurde mit diesem Key ein bestimmes Request-Volume zur Verfügung gestellt. Sobald dieses aufgebraucht ist, können Anfragen auf die API nicht mehr durchgeführt werden und Enden mit einem response `Status: 403 Forbidden` enden. In diesem Fall müssen sie mit den Entwicklern von [languagetoolsplus](https://languagetoolplus.com/) Kontakt aufnehmen und diese nach einem neuen Key bitten. Der jetzige key ist im Camunda BPMN To Be Model hinterlegt, jedoch ist unklar wie lange dieser noch gültig ist und kann zum Zeitpunkt des testens bereits abgelaufen sein.


Die Credentials können sie im To Be Process bei den `http-connector` einstellungen anpassen gehen.

**API Key "Plagiarism Checker"**

* Hosting
* API Keys etc
* Sobald ich meinen Proxy entferne, wird der Upload nicht funktionieren... ich habe euch die ... zur Verfügung gestellt.

## Presentation
* Link zu dem Video / zu der Präsi