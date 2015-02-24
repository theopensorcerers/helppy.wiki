# Open SMB share & copy the Web App

* Open SMB share
```
smb://playground.eca.ed.ac.uk/playground_people
```
* Go to your user folder e.g. `s1156107`
* Copy the content of the web application folder into the `html` folder.

# Configure MySQL Workbench & load dump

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
