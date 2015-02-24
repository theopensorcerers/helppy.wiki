# Copy the Code

* Open SMB share
```
smb://playground.eca.ed.ac.uk/playground_people
```
* Go to your user folder e.g. `s1156107`
* Copy the content of the web application folder into the `html` folder.

# Copy the Database

* Open workbench
* Add connection
Connection Name: playground.eca.ed.ac.uk
Connection Method: TCP/IP
Hostname: playground.eca.ed.ac.uk
Username: Your user e.g. `s1156107`
Password: Your password
Default Schema: Your user e.g. `s1156107`

You will find the password & username in the file `database_info.txt` at the root of your shared folder.

* Load the dump the usual way but remove the following lines creating the schema:
```sql
CREATE DATABASE  IF NOT EXISTS `helppy` /*!40100 DEFAULT CHARACTER SET utf8 */;
USE `helppy`;
```

# Modify defines.php

In your MAMP/htocs/php/defines.php folder the parameters should be:
```php
<?php
$db_hostmame = "localhost";
$db_username = "root";
$db_password = "root";
$db_dbase    = "helppy";
$baseurl     = "http://localhost:8888";
?>
```

Modify this file in your user folder where you previously copied the content of the web app: playground_people/s-------/html/php/defines.php 
and replace the code by this one, replacing the - with your user name and password used perviously (in the file `database_info.txt` at the root of your shared folder):
```php
<?php
$db_hostmame = "localhost";
$db_username = "s-------";
$db_password = "------------";
$db_dbase 	 = "s-------";
$baseurl	 = "http://playground.eca.ed.ac.uk/~s-------";
?>
```
