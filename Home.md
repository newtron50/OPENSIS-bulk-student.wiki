## Opensis-ce bulk student creation program ##
### -- version 0.9 (as of 4/19/18)### 
Opensis-CE has been a very useful tool for schools in managing student information.  This program was created to aid in creating a mass student upload to get lots of students into the program without too much hassle.  There are many ways that OPENSIS-CE can be configured & modified for an institution's use.  This program deals only with the base information.  

++ 4/19/2018 -- First commit. Current operational: creating BASIC student account ONLY.  Future commits will include parent/primary & secondary contact information. 

Some things this will require:

  1- Comfort & ability to create a backup of your OPENSIS-CE database and restore the database from a .sql file.  !!ALWAYS CREATE AND STORE A SECURE BACKUP OF YOUR DATABASE BEFORE RUNNING THIS PROGRAM!! 

  2- Access to your OPENSIS-CE server and the MYSQL credentials (there are several ways to do this) to insert data into the opensis database.

  3- The ability to upload these project files to the server that runs your opensis instance.  It is possible to run it remotely, but I won't go into that now.

  4- Be familiar with editing files.  You will need to edit the config.php file with your mysql credentials.  Creating a CSV file  (or modifying the example one) that will contain your student data.

 