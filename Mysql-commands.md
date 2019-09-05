# Kommandon

## Skapa en ny user

grant all privileges on *.* to 'username'@'localhost' identified by 'password';

## SQL database commands

create table test (int unsigned auto_increment, primary key (id)) engine=innodb; makes a table called test;

alter table test add body varchar(255) not null; alters the table and adds a new field called body which cannot be null;

desribe (tablename); shows all tables in the database;

show database/table;

insert into TABLE (fält) values (värden);

insert into (fält, fält, fält) values ("värden", "värden", "värden");

alter table tweet add created_at timestamp NULL, add updated_at timestamp NULL;

select fält(*) from TABLE;

use database;

create database/table

update tweet set body="Whatever the fuck", author="Whatever", updated_at = now() where id = 6;

show databasename