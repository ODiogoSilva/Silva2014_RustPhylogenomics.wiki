### A short tutorial on creating a mySQL database using the command line:

* Access mySQL with root privileges (asking for password):

`mysql -u root -p`

* Create database:

`create database database_name;`

* Allow your user to connect to the database:

`grant usage on *.* to youruser@localhost identified by 'yourpassword';`

* Grant all privileges on the created database to your user:

`grant all privileges on database_name.* to youruser@localhost;`