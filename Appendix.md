1. [Obstacles and Challenges](#challenges)
2. [User Manual](#usermanual)
3. [Presentation](#presentation)

## Obstacles and Challenges <a name="challgenges"></a>
* Receiving Task --> POST Requests die den Task triggern per Unique ID
* Plagiarism Checker API --> Proxy

## User Manual <a name="usermanual"></a>
In order to be able to run the process through to the end without errors, a few points must be taken into account. These points are explained in this subchapter.

#### Running a Web Server
Since PHP scripts are used in two specific situations, an environment that can interpret PHP code is required for their execution. For this reason, it must be ensured that a web server (hosted or locally operated) is used on which PHP is installed. The PHP files can then be stored on the web server and can be accessed/executed afterwards.  

#### Modification PHP Script "index.php"
To make sure that the data entered in the [Online Form](https://github.com/DigiBP/DigiBP_Sbrinz/wiki/5.-Technical-Implementation#onlineForm) is written correctly into the database, the PHP script "index.php" must contain your personal database credentials. In the PHP script, the following four self-explanatory variables must be adjusted.

    $servername = "SERVERNAME_OF_THE_DATABASE";
    $username = "USERNAME";
    $password = "PASSWORD";
    $dbname = "DATABASE_NAME";

The premise that the credentials can be entered in the file is therefore an already installed and working database.

#### MySQL
test

* Hosting
* API Keys etc
* Sobald ich meinen Proxy entferne, wird der Upload nicht funktionieren... ich habe euch die ... zur Verfügung gestellt.

## Presentation
* Link zu dem Video / zu der Präsi