**Navigation**
* [Install instructions docker](#database-install-instructions-docker)
* [Install instructions traditional](#database-install-instructions-traditionally)
* [Database tables](#database-tables)

## Database install instructions Docker

1. Install Docker
    ```shell
    $ sudo apt install docker.io
    ```

2. Pull docker image for postgres
    ```shell
    $ sudo docker pull postgres
    ```

3. Run docker image
    ```shell
    $ sudo docker run -p 5432:5432 --name postgres -e POSTGRES_PASSWORD=[password] -e POSTGRES_DB=[Database name] -d postgres
    ```


## Database install instructions traditionally
We used PostgreSQL on Ubuntu 20.04, so this instructions is for that configuration.
1. Refresh your server's local package index:
    ```shell
    $ sudo apt update
    ```
2. install postgres:
    ```shell
    $ sudo apt install postgresql postgresql-contrib
    ```
3. change the password of the postgres user:
    ```shell
    $ sudo -i -u postgres
    $ psql
    \password
    \q
    $ exit
    ```
4. Create a database:
    ```shell
    $ sudo -u postgres createdb [Database Name]
    ```
5. [**OPTIONAL**] Now that postgres is installed and we created a database, we now need to make sure that we can access the database from outside of the server. For this we need to edit some files on the server and you need to obviously make sure that the firewall is set up correctly or that you have port forwarded the port 5432.

    1. Find out where your `postgresql.conf` file is located by executing the following commands:
        ```shell
        $ sudo -i -u postgres
        $ psql -U postgres -c 'SHOW config_file'
        $ exit
        ```
    2. Edit the file and add the line `listen_address = '*'` at the end.
        ```shell
        $ nano [path to postgresql.conf file]
        ```
    3. Find out where `pg_hba.conf` is located by using:
        ```shell
        $ grep pg_hba.conf [Path to postgresql.conf file]
        ```
    4. Add the following line to the end of the file:
        ```
        host    all             all             0.0.0.0/0               md5
        ```
        This will allow traffic from all ip-addresses. You can also specify specific IP-addresses from which you can connect the database.
6. After you have done this you'll have to restart the postgres service:
    ```shell
    $ systemctl restart postgresql
    ```
    If you still can't access the database try restarting the server by using:
    ```shell
    $ sudo reboot now
    ```




## Database Tables
For this project we have defined Database tabled which are needed to keep the API running. You need to execute the following statements in order to make sure the database is configured correctly.
```sql
create table address
(
    id       serial primary key,
    street   varchar,
    number   integer,
    city     varchar,
    postal   varchar,
    addition varchar
);

create table building
(
    id          serial primary key,
    address_id  integer references address,
    name        varchar
);

create table institute
(
    id   serial primary key,
    name varchar
);

create table building_institute
(
    id           serial primary key,
    building_id  integer references building,
    institute_id integer references institute
);

create table elective_course
(
    electivecoursecode varchar(15) primary key,
    electivecoursename varchar(255),
    description        text
);

create table users
(
    id        serial primary key,
    user_name varchar,
    password  varchar,
    authority varchar,
    enabled   boolean
);
```

