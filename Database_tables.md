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
