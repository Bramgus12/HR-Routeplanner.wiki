To run this api on your own computer, follow these steps:
1. You have to download Intellij IDEA community or ultimate (Eclipse will probably also work).
2. Clone the GitHub Repo to a place where you can find it easily.
3. Open the Back-end folder in IDEA.
4. Choose the newest Java 11 version available.
5. For the 3 points below we also made example files. These files are in the resources folder on github
6. Create a file that is called: `Database_config.properties` that has the layout 
like this below and put it in the folder `~/ProjectC/Back-end/src/main/resources`

    ``` properties
    # Full jdbc url of the database
    db_url=jdbc:postgresql://[host]:[database port]/[Database name]
    # Username of the database
    db_username=[username]
    # Password of the database
    db_password=[password]
    # Url of the database with the port
    db_url_short=[host]:[database port]
    # Name of the database
    db_name=[database name]
    ```
    
7. Create a file that is called: `file_path.properties` that has the layout like this below and put it in the folder `~/ProjectC/Back-end/src/main/resources`. The folder needs to have two subfolders that are called ElectionCourse and Locations

    ``` properties
    # The path to your resources folder
    file_path=src/main/resources/
    ```
8. Create a file that is called: `application.properties` that has the layout like one of the types below and put it in the folder `~/ProjectC/Back-end/src/main/resources`
    ``` properties
    # The port the server runs on
    server.port=8080

    # Enable response compression
    server.compression.enabled=true

    # The comma-separated list of mime types that should be compressed
    server.compression.mime-types=text/html,text/xml,text/plain,text/css,text/javascript,application/javascript,application/json

    # Compress the response only if the response size is at least 1KB
    server.compression.min-response-size=1024

    # Disable Stack Trace error
    server.error.include-stacktrace=never
    ```
9. Run the file `ProjectsApplication.java` which is located in the `~/ProjectC/Back-end/src/main/java/com/bramgussekloo/projects` folder. 
10. You're good to go. The back-end will run at `localhost:8080` and if you want to go to the interactive documentation you will have to go to `localhost:8080/swagger-ui/index.html`
