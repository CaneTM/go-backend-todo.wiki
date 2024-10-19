# Go

Go can be downloaded [here](https://go.dev/doc/install).

# Postman

Postman is a tool used to test out endpoints. It can be downloaded [here](https://www.postman.com/downloads/) (you do not need to create an account).

# MySQL 

You will need to install MySQL. You can follow the directions [here](https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/).

You can additionally install MySQL Workbench, which offers a GUI for interacting with the database tables. Can be downloaded [here](https://dev.mysql.com/downloads/workbench/). 

## Setting Up A Database

This goes over how to set up a sample database with a sample table. This table was taken from the Go website.

- Open your terminal/command prompt/Powershell/etc.

- At the command line, log into your DBMS using the username and password you chose during installation. Your username is likely root, so you would run: `mysql -u root -p`

- At the `mysql` command prompt, create the `GoBackendTodo` database: `create database GoBackendTodo;`

- Change to the database you just created so you can add tables: `use GoBackendTodo;`

- Run the demo SQL script in the `db` folder to create the `album` table: `source /path/to/db/demo.sql`

- To verify that the script ran successfully, use a `SELECT` statement to view the contents of the `album` table: `SELECT * FROM album;`

- You can also view the table in MySQL Workbench if you prefer that, too
