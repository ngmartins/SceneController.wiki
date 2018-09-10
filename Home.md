# HomeSceneController by ngmartins
## To run this project please make sure you have:
* JDK 8 or above - ([you can found it here](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html)).
* Apache Maven 3.5.2 or above - ([you can found it here](https://maven.apache.org/)).

## To run this project please follow these steps:
1. Clone this Repository: `git clone https://github.com/ngmartins/SceneController.git`.

2. Inside the Repo directory run the command: `mvn clean install`.
This command will run the implemented unit tests and compile the project. 
The first time you run this command it will take a while to be completed. That’s normal and happens because maven are downloading the required dependencies.

3. Once the compilation is completed, the folder `\target` is created inside the Repo directory. Enter in `\target` and run: `java -jar gs-rest-service-0.1.0.jar`. 

4. The service is running now. Hope you enjoy it!

## How it works?
A sample of configuration file named `SceneConfig.xml` is automatically copied to `\target\conf` folder after project compilation.
This file is parsed on the server start-up. You can replace it or edit it, but you will need to stop the application and re-run it (see point 3). The `SceneConfig.xml` file's name, file's format and file's structure shouldn’t be changed.

This application exposes an endpoint to receive Http POSTs. You can use a HTTP tool like Postman, or just use your browser. Example - POST: `http://localhost:8080/scene/:id`.
Once you ask for a scene that exists in the `SceneConfig.xml` configuration file, all the scene's actions will executed and logged into the app terminal.

## How can I know if it really works?
Well, my little trick is that this app exposes a second secret endpoint. 

Hint: Try to POST: `http://localhost:8080/service1.local/ligths/22/on`

Every time a device interaction must be executed, the app make a POST to this endpoint. IF and only IF the POST was succeeded, the message with the format "`The state of device :devType :devID was changed to :devStatus`" is logged.

