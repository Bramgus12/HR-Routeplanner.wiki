## Table of contents
* [Requirements](#requirements)
* [Back-end](#back-end)
* [Front-end](#front-end)
* [Database](#database)
* [Service](#service)
* [Keeping up-to-date](#keeping-up-to-date)

## Requirements
* Ubuntu LTS Server
* Minimum 2GB of RAM
* Knowledge of Ubuntu & common Bash commands
* Latest LTS of NodeJS
* OpenJDK
* [PostgreSQL](Database_install)

How to install NodeJS:
```shell
$ curl -sL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

How to install OpenJDK:
```shell
$ sudo apt install default-jdk
```

## Back-end
1. Clone repository to a place where you can find it easily. (E.g. `/usr/share/hr-routeplanner`)

2. For the 3 points below we also made example files. These files are in the resources folder.

3. Create a file that is called: `Database_config.properties` that has the layout like this below and put it in the folder `~/HR-Routeplanner/Back-end/src/main/resources`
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

4. Create a file that is called: `file_path.properties` that has the layout like this below (if you want to use that folder as your resources folder. Otherwise specify the right folder) and put it in the folder `~/HR-Routeplanner/Back-end/src/main/resources`

    The folder needs to have two subfolders that are called ElectionCourse and Locations

    ```properties
    # The path to your resources folder
    file_path=src/main/resources/
    ```

5. Create a file that is called: `application.properties` that has the layout like one of the types below and put it in the folder `~/HR-Routeplanner/Back-end/src/main/resources`  
    ``` properties
    # the port the server runs on.
    server.port=443

    # Enable response compression
    server.compression.enabled=true

    # The comma-separated list of mime types that should be compressed
    server.compression.mime-types=text/html,text/xml,text/plain,text/css,text/javascript,application/javascript,application>

    # Compress the response only if the response is at least 1KB
    server.compression.min-response-size=1024

    # Disable stack trace in the api response
    server.error.include-stacktrace=never

    # Enable ssl
    server.ssl.enabled=true

    # Tell the server where to look for the keystore (SSL certificate)
    server.ssl.key-store=classpath:[name of the keystore file]

    # Type of the keystore
    server.ssl.key-store-type=PKCS12

    # The password of the keystore
    server.ssl.key-store-password=[password]

    # Alias provided in the keystore
    server.ssl.key-alias=[alias]

    # Provider of the keystore
    server.ssl.key-store-provider=SUN
    ```

6. Get an ssl-certificate:
    1. Make sure the universe repo is installed via apt and that it is updated:
        ```shell
        $ sudo apt update
        $ sudo apt install software-properties-common
        $ sudo add-apt-repository universe
        $ sudo apt update
        ```
    2. Install certbot and get the certificate.
        ```shell
        $ sudo apt-get install certbot
        $ sudo certbot certonly --standalone
        ```
    3. Use the following commands to make sure the key is ready for a Spring boot application.
        ```shell
        $ sudo su
        $ cd /etc/letsencrypt/live/[domain name]
        $ openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out keystore.p12 -name tomcat -CAfile chain.pem -caname root
        $ exit
        ```
    4. Now put the keystore in the resources folder of your project to let Spring handle the ssl certificate:
        ```shell
        $ sudo cp /etc/letsencrypt/live/[domain name]/keystore.p12 /[specify path]/HR-Routeplanner/Back-end/src/main/resources/keystore.p12
        ```
    5. Your ssl certificate is good to go.

7. Put the file `HttpsRedirectConf.java` in the folder `~/HR-Routeplanner/Back-end/src/main/java/com/bramgussekloo/projects` with the following code in it:
    ```java
    package com.bramgussekloo.projects;

    import org.apache.catalina.Context;
    import org.apache.catalina.connector.Connector;
    import org.apache.tomcat.util.descriptor.web.SecurityCollection;
    import org.apache.tomcat.util.descriptor.web.SecurityConstraint;
    import org.springframework.boot.web.embedded.tomcat.TomcatServletWebServerFactory;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;

    @Configuration
    public class HttpsRedirectConf {
        private final static String SECURITY_USER_CONSTRAINT = "CONFIDENTIAL";
        private final static String REDIRECT_PATTERN = "/*";
        private final static String CONNECTOR_PROTOCOL = "org.apache.coyote.http11.Http11NioProtocol";
        private final static String CONNECTOR_SCHEME = "http";


        @Bean
        public TomcatServletWebServerFactory servletContainer() {
            TomcatServletWebServerFactory tomcat =
                    new TomcatServletWebServerFactory() {

                        @Override
                            protected void postProcessContext(Context context) {
                            SecurityConstraint securityConstraint = new SecurityConstraint();
                            securityConstraint.setUserConstraint(SECURITY_USER_CONSTRAINT);
                            SecurityCollection collection = new SecurityCollection();
                            collection.addPattern(REDIRECT_PATTERN);
                            securityConstraint.addCollection(collection);
                            context.addConstraint(securityConstraint);
                        }
                    };
            tomcat.addAdditionalTomcatConnectors(createHttpConnector());
            return tomcat;
        }

        private Connector createHttpConnector() {
            Connector connector =
                    new Connector(CONNECTOR_PROTOCOL);
            connector.setScheme(CONNECTOR_SCHEME);
            connector.setSecure(false);
            connector.setPort(80);
            connector.setRedirectPort(443);
            return connector;
        }
    }
    ```

## Front-end
1. Move into `~/HR-Routeplanner/Front-end`
2. Install the Angular CLI (globally)
    ```shell
    $ npm install -g @angular/cli
    ```
3. Install the project dependencies:
    ```shell
    $ npm install
    ```
4. Build the front-end
    ```shell
    $ ng build --prod
    ```
5. Copy the files of the just built front-end from `dist/hr-routeplanner-frontend/` to `~/HR-Routeplanner/Back-end/src/main/resources/static/`

## Database
PostgreSQL installation instructions & database tables can be found on [this wiki page](Database_install).

## Service
1. Now we want to have the jar running as a service. So make a file in `/etc/systemd/system` that is called `hr-routeplanner.service` and put the following in it:
    ```properties
    [Unit]
    Description=HR-Routeplanner webserver

    [Service]
    User=[username]
    ExecStart=authbind --deep /usr/bin/java -jar [path to jar]
    TimeoutStopSec=10
    Restart=on-failure
    RestartSec=5

    [Install]
    WantedBy=multi-user.target
    ```
2. Run the service by first reloading the systemctl daemon and then starting the service:
    ```shell
    $ sudo systemctl daemon-reload
    $ sudo systemctl start hr-routeplanner.service
    $ sudo systemctl enable hr-routeplanner.service
    ```

## Keeping up-to-date
In order to keep the deployed server up-to-date with the repository you could choose to make a deployment script that stops, updates & starts the webserver without the need of manual labour. Make sure that all files and folders are readable and writable by all programs and users. 

Example `deploy.sh`:
```shell
echo "Turning off webserver"
sudo systemctl stop hr-routeplanner
sudo systemctl disable hr-routeplanner

echo "Removing old HR-Routeplanner directory"
rm -rf HR-Routeplanner

echo "Cloning into HR-Routeplanner"
git clone --single-branch https://github.com/Bramgus12/HR-Routeplanner

echo "Copying environment files"
cd environment-files
cp backend/HttpsRedirectConf.java ../HR-Routeplanner/Back-end/src/main/java/com/bramgussekloo/projects/HttpsRedirectConf.java
cp keystore.p12 ../HR-Routeplanner/Back-end/src/main/resources/keystore.p12
cp backend/application.properties ../HR-Routeplanner/Back-end/src/main/resources/application.properties
cp backend/file_path.properties ../HR-Routeplanner/Back-end/src/main/resources/file_path.properties
cp backend/Database_config.properties ../HR-Routeplanner/Back-end/src/main/resources/Database_config.properties
cp frontend/api_keys.ts ../HR-Routeplanner/Front-end/src/app/3rdparty/api_keys.ts
cd ..

echo "Building front-end"
cd HR-Routeplanner/Front-end
npm install
npx ng build --prod
mv dist/projectc-front-end/* ../Back-end/src/main/resources/static/

echo "Building back-end"
cd ../Back-end
./gradlew build jar
mv build/libs/*.jar build/libs/server.jar

cd ../..
chmod -R ugo+rw HR-Routeplanner

echo "Starting the webserver"
sudo systemctl start hr-routeplanner.service
sudo systemctl enable hr-routeplanner.service

```

This works with this folder structure where the git repo is `/usr/share/HR-Routeplanner/` which will be generated by the `deploy.sh` script:
```
- /usr/share/hr-planner
    - /HR-Routeplanner
        - /...
    - /deploy.sh
    - /environment-files
        - /backend
            - /Database_config.properties
            - /WebMvcConfig.java
            - /application.properties
            - /HttpsRedirectConf.java
            - /file_path.properties
        - /frontend
            - /api_keys.ts
        - /keystore.p12
    - /res
        - /ElectiveCourse
        - /Locations
```
