> 1. [Prerequisites](#prereqs)
> 2. [Conversational AI](#chatbot)
> 3. [Online Form](#onlineForm)
> 4. [Database](#database)
> 5. [Service Integration: Trigger the Camunda receiving task](#integromat)

> ## Prerequisites <a name="prereqs"></a>
> In order to realize the project and carry out the technical implementation, a number of prerequisites had to be met. The following list shows the preparations made.

> * Installation of the Camunda Modeler to model the processes
> * Registration on GitHub and creation of an account
> * Download and installation of Git for Mac or Windows
> * Download and installation of a source code editor e.g. Visual Studio Code
> * Registration on Heroku
> * Configuration of Heroku for Camunda application deployments
> * Registration on Integromat and creation of an account
> * Registration on Google and creation of an account
> * For support purposes Postman was installed too

> Before the technical implementation could be started, it had to be ensured that a working process executable in Camunda could be deployed without errors. Only when this prerequisite was given, we were able to start with the technical implementation.

> ## Conversational AI <a name="chatbot"></a>
> The first technical implementation was a conversational AI in the shape of a chatbot. For this, the natural language platform Dialogflow from Google was used, which enables the user to design a conversational user interface. After logging in with the Google account, the following intents were created or extended:
> * Default Fallback Intent
> * Default Welcome Intent
> * Goodbye intent
> * ReceiveID Intent
> * UploadPaper Intent

> The various utterances were not listed in the Wiki for the sake of clarity and convenience. They can be found under the following [link](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/files/Intents). For each intent there is a JSON file and there is also a common text-file, which contains all the intents and utterances.

> For the entities, only one regexp entity with the name "ID" was used. It identifies the IDs sent by the authors so that they can be forwarded to the corresponding department. This IDs are used so that the authors' data data can be further processed in the following steps. The regex used is `[a-f0-9]{13}` and is stored under the following [link](https://github.com/DigiBP/DigiBP_Sbrinz/tree/master/files/Entities) as a JSON file. The following screenshot illustrates the entity described.

> ![Entity](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Chatbot_Entities.png)

> The next figure illustrates the chat flow between the author and the chatbot. The author starts the conversation and tells the chatbot that he would like to upload a scientific article for correction. The chatbot responds by sending the author a link to a web page and asks the author to send the ID generated there back to the chatbot, after entering the information needed on the web page. After the author has entered and submitted the information in the web form, he sends the ID generated there back to the chatbot. The chatbot thanks the author and the conversation slowly comes to an end. 
> ![Chat flow](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Chatbot_conversation.png)

> After the chatbot and the author have said their goodbyes, the process ends here temporarily for the author.  

> ## Online Form <a name="onlineForm"></a>
> To submit the article, the author needs to access the web page as requested by the chatbot and to submit his information. The URL that the chatbot provides to the author leads to a hosted website, whose logic is implemented using PHP. While for the HTML and CSS part a [Bootstrap template](https://startbootstrap.com/themes/freelancer/) was downloaded and adapted, the PHP script was created independently by the Sbrinz group. The web page named index.php can be found under the following [link](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/files/PHP/). 

> The following figure shows the web page that is displayed in the browser when the URL is called. The author may enter his first name, last name, the desired conference and the text of his article.

> ![Empty Form](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Form_page_empty.png)

> The next figure shows the web page that is displayed in the browser after the author has filled in the information needed submitted the form. If the information is complete, the author gets back an ID. This indicates that the submitted information has been successfully stored in the database. The author can now provide the ID to the chatbot.

> ![Empty Form](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Form_page_successful.png)

> The ID is regenerated after each submit. This ensures that the ID is assigned once for a corresponding text. Revised articles thus receive a new ID.

> ## Database <a name="database"></a>
> After the author has entered and submitted the information on the website, the information is stored in a relational database, which is also hosted on a server. The PHP script ensures that the data is correctly written into the database using an INSERT statement. The database used is MySQL. The following figure shows the content of the database with some tuples.

> ![Database content](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/database_content.png)

> The data contained in the database serves the purpose of storage. It is retrieved in a subsequent step in order to provide the relevant departments with the necessary information. Since the database used has only one single table and thus no relationships to other tables exist, the illustration of an Entity-Relationship-Model/-Diagram was deliberately omitted at this point. The table used has the following properties. 

> ![Database content](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/database_properties.png)

> The properties for the table were chosen in such a way that, as already mentioned in Chapter 2 under [Scope and Delimitations](https://github.com/DigiBP/DigiBP_Sbrinz/wiki/2.-Project-Information#scopeanddelims), they are only sufficient for this project. As soon as longer texts have to be uploaded or the author information has to be extended, the properties can be adjusted and further tables can be added. For the scope of the project, however, the properties were deliberately chosen that way. An export of the database can be found under the following [link](...). <- TO DO! DO NOT FORGET!

> ## Service Integration: Trigger the Camunda receiving task <a name="integromat"></a>
> To ensure that the relevant department in the organization receives a notification of the author's intentions, a service integration ensures that the chatbot forwards the contained ID accordingly. For this purpose a service integration through Integromat was implemented. The following figure illustrates the applied Integromat scenario.

> ![Integromat Scenario](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Integromat_Scenario.png)

> The scenario starts with a webhook, which is triggered by Dialogflow by receiving the ID provided by the author. Then, based on the received ID, an SQL query is made to the database server, where the first name, the last name and the text of the article are queried. The information received is used to generate an e-mail that is sent to the Content Manager and his department so that they know that there is a new task for them in Camunda. The following figure illustrates the received e-mail.

> ![Send Mail](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Mail_from_chatbot.png)

> After the e-mail has been sent, the last module from the Integromat scenario ensures that the data from the e-mail is also forwarded to Camunda using an HTTP POST request to the URL `https://digibp-sbrinz.herokuapp.com/rest/message`. A receiving task, which is modeled at the swimlane level of the Content Manager, accepts the request and forwards the received information to the next user task. 

> To ensure that the process runs smoothly and unimpeded, a corresponding scheduling setting in the Integromat is required. Otherwise the author will trigger the webhook by providing the ID to the chatbot and the webhook will run within seconds before the receiving task is even initiated in Camunda. For this reason, in practice, it is recommended to select a run scenario such as "At regular intervals" for scheduling. This ensures that the scenario is repeated, for example, every 15 minutes, so that the receiving task can be executed without interruptions.

> The used Integromat scenario can be found [here](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/files/Integromat/) as JSON file.

> ## Decision ... <a name="..."></a>

> ## Service Integration: Spell Checker API <a name="..."></a>


> ## ... <a name="..."></a>
> * ~AI - Dialogflow~
> * ~PHP Website~
> * ~MySQL DB~
> * ~Integromat~
> * ~Mail~
> * ~Receiving Task~
> * DMN
> * API 1
> * API 2
> * PHP Proxy
> * Benutzer und Rollen

> ### Service Integration: Plagiarism Checker API
> Lorem Ipsum <br/>
> Lorem Ipsum <br/>
> Lorem Ipsum <br/>
> Die zweite PHP Seite welche sich auf dem webserver befindet .... 
> ### PHP Proxy
> ![Proxy](https://github.com/DigiBP/DigiBP_Sbrinz/blob/master/images/Model_Proxy.png)