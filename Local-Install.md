 - [Forking the repo](#forking-the-repo)
 - [Navigating in OSX terminal application](#navigating-in-osx-terminal-application)
 - [Cloning the repo](#cloning-the-repo)
 - [Installing the repo's dependencies](#installing-the-repos-dependencies)
 - [Setting up a local MySQL database](#setting-up-a-local-mysql-database)
 - [Creating an Instagram API client and secret key](#creating-an-instagram-api-client-and-secret-key)
 - [Local environmental variable implementation of client and secret key](#local-environmental-variable-implementation-of-client-and-secret-key)
 - [Running FanCrawl locally](#running-fancrawl-locally)

---
####Forking the repo
To instal FanCrawl on your local machine (assuming it is a mac).

Navigate to http://www.github.com/julesmoretti/fancrawl then click on `fork` to fork the repo (AKA a Repository or in a more comprehensive terminology the project).

Once the repo has been forked on your account (basically copied while still linked to the original project) find it in your Repositories list and once in there you will see on the right hand side of it something called `HTTPS clone URL`, copy the link for the next steps...


####Navigating in OSX terminal application
Open Apple's terminal application.

In there you will want to navigate to a directory where you want to store the project on your machine.

By default when you load your terminal you will be at the current users level. In order to see the folders and files contained within you can type in `ls` and <kbd>return</kbd>, or if you also want to include hidden files `ls -a`.

To navigate through those folders, say into the **Documents** folder, you would at this point de `cd Documents` and hit <kbd>return</kbd>. If you do another `ls` in there you will see the content of the folder.

If you want to go back one directory you can do so by typing `cd ..` and <kbd>return</kbd>. Again do another `ls` and you should see the current users files and folders.

Say you get lost and you want to default back to the current users folder you can do so with `cd ~`.


####Cloning the repo
Ok so now that you know how to navigate, go to the location where you want the repo to live on your local machine. Note that when you copy the repo it will all be contained within a folder called in this case **fancrawl**.

All you got to do is at this point is:
```
git clone https://github.com/userna../fanc.......git
```
It should copy the repo entirely.

Once that is complete go into the repo using `cd fancrawl`, you are now at the heart of the repo.


####Installing the repo's dependencies
FanCrawl comes with a bunch of dependencies that are listed [here](Dependencies), those are not saved in the repo to keep the project folder as light as possible and keep only the essential information.

To install those while still in your terminal, make sure that you have [NPM](https://www.npmjs.org/) already installed, which you can simply verify by running the following command `npm --version` if a version like say `1.4.7` shows up on your terminal then you can proceed. 

If not then you will need to run the following command:
```
curl -L https://npmjs.org/install.sh | sh
```
After this you should have npm installed, do a simple check to be sure with `npm --version`.

At this point you are ready to install the dependencies by running:
```
sudo npm i
```

This will download all the dependencies after you typed in your root password.
If you do not have the root password try simply `npm i`.

####Setting up a local MySQL database
Perhaps this is your first time running MySql on your machine. If so here are a few steps to install MySql on your machine locally.

For mac users, go to the following link ["MySQL download page"](http://dev.mysql.com/downloads/mysql/) and go through registrations etc...

Once you have downloaded the file, install it on your machine.

You can now start it up by opening a terminal, and typing: 'sudo /Library/StartupItems/MySQLCOM/MySQLCOM start' and entering in your password if it asks.

You will need to do a couple more things in order to make life easier. See, when you open a terminal and type:

```
mysql
```

It's going to tell you that it can't find that command. This is because the shell doesn't know where to look for it yet. If you're only going to be playing around with it once, and only once, you can type these commands into the terminal one at a time:

```
alias mysql=/usr/local/mysql/bin/mysql
alias mysqladmin=/usr/local/mysql/bin/mysqladmin
```

This will make it start working, however the second you close terminal, it's going to forget again where `mysql` and `mysqladmin` are.

As a more long term solution, we're going to edit your PATH.

Every time you open terminal, it goes through a couple of files to set things up the way you like it. Every time you open terminal it refers to these files, so if you set it up once it will always know where to look for MySQL. That's what we're going to do next, tell it (in a permanent way) that mysql exists, and where it lives.

First, open up Terminal and type:

```
cd
```

Then press enter. This just gets you to your home folder (if you aren't already there.) Now type:

```
open .profile
```

Press enter. There's a good chance it's going to give you an error message, but that's ok too. If it does, enter the next command:

```
touch .profile
```

Then go back and try the open .profile line again. It should create a file called .profile, and then open it in textedit. If you were able to just open it, there are probably some lines of text here, but if not it will just be blank. You can ignore any text that is already there, and copy in the next lines:

```
export PATH=${PATH}/usr/local/mysql/bin/
```

The only space should be the one after export and before PATH. If there is another space somewhere, it won't work.

Now use can access your MySQL by typing `mysql -u root -p ` if asked for a password just press <kbd>return</kbd> since we have not set any password.

Now you should see something like:
```
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 22
Server version: 5.6.23 MySQL Community Server (GPL)

Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
```

You are now inside MySQL, type `show databases;` to see a list of current databases. If you want to drill down further into those database you can type 'use databaseName;' where databaseName is the name of the desired database you want to look into. Once you are inside the specific dataBase you can look up the tables for that one by typing 'show tables;'.

And so on...

 To get out of MySQL simply type `exit` and <kbd>return</kbd> to get out and back into the terminal.

<hr>

FanCrawl uses a MySQL database to store information from Instagram. The main package to hook FanCrawl node.js to MySQL has already been downloaded from the dependencies section above using 'npm install', but we need to do a few more things:
 - Secure it further with a better password
 - Change the character sets so that it can take utf8mb4
 - Propagate it with relevant database names and tables to keep the information organized


Lets change the character sets so that it can take utf8mb4. Meaning that your database will be able to handle emoji icons etc from Instagram...

To do so navigate to `/usr/local/etc/` and do an `ls` to see if there is a file called `my.cnf` existant.

If there is then edit it using `vi my.cnf' otherwise lets create one by typing:
```
touch my.cnf
```
Once you have created one and you have to then run `vi my.cnf` to it edit the file and add the following to it by inserting text, which you can do by using the <kbd>i</kbd> button on your keyboard:
```
[client]
default-character-set = utf8mb4

[mysql]
default-character-set = utf8mb4

[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
```
Once that has been inserted, you can escape this insertion mode by pressing the <kbd>esc</kbd> key. And to save the file press and hold <kbd>shift</kbd> and punch in twice <kbd>z</kbd>.

You have just converted your database for funky character sets.

Then lets go to your local repo directory in terminal.

We need to add the right structure to the database by creating a database Name and a series of tables with their respective columns... sounds crazy right? Conveniently I have set up a file that has all of it ready to go called `schema.sql` which you should be able to see in the repo.

You will only need to run this file once on set up after that your database will have the right structure.

To do so run:
```
sudo mysql -u root -p < schema.sql
```
or
```
mysql -u root -p < schema.sql
```
If there are no error messages then you are all good.


Lets protect this new structure by adding or changing the MySQL root password. To do so we need to get into MySQL and do it from there. But to get into MySQL we need to check that the MySQL local server is running and to do so you can run:

```
mysql.server status
```
if the result is `SUCCESS! MySQL running (01234)` then you are good! Other wise if it says `ERROR! MySQL is not running` then you will need to start it up by running:
```
mysql.server start 
```
And at that point you should get the following response:
```
Starting MySQL
. SUCCESS! 
```
If you get anything else, then you are going to have to go through the interweb and troubleshoot your error.

Now say that all went well, in terminal of your local repo, if you have no macbook password on your machine, type in:

```
mysql
```
which should take you into the MySQL! Where you will see something like:

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.6.17 Homebrew

Copyright (c) 2000, 2014, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
```
Otherwise if you do have a password use the following and enter your machines password
```
mysql -u root -p
```
if that failed try
```
sudo mysql -u root -p
```

Now you should be inside the MySQL if everything went well. If that is the case you will need to run the following commands one line at a time and changing the `new-password` to the password you want your MySQL to have:
```
UPDATE mysql.user SET Password = PASSWORD('new-password.') WHERE User = 'root';
FLUSH privileges;
exit;
```
You have just successfully added a root password to your MySQL!

Lets verify that it worked properly.

Go into your MySQL database again but this time by typing: 
```
mysql -u root -p fancrawl
```
It will prompt you for your MySQL root password and if you entered it right you will be inside MySQL directly into the fancrawl database.

Lets see that our tables are there. To do so type `show tables;` and you should get something like this:
```
+--------------------+
| Tables_in_fancrawl |
+--------------------+
| access_right       |
| beta_followers     |
| s_followed_by      |
| s_following        |
+--------------------+
```
If that is the case then you successfully set up your database!

One last step, currently FanCrawl uses an access_right table to check who can use it or not. And right now it is empty so no one can use it. You will need both your Instagram User Name and ID for security. You can find your Instagram User Name from within Instagram when you press the edit your profile button and is located right under your full name, and to look your ID up please do so from this website http://jelled.com/instagram/lookup-user-id 

Now that you have your own data lets insert it into the access_right table.

Still within MySQL type in:
```
insert into access_right SET fancrawl_username = 'your_user_name', fancrawl_instagram_id = 12345678;
```
And press return and if there is no error messages then you have successfully inserted those info in the table. You can check it by running:
```
select * from access_right;
```
And hopefully see your User Name and ID in there.

Type `exit` to get out of MySQL. And you should be done with your local MySQL setup!


####Creating an Instagram API client and secret key
This step is pretty straight forward to just go to http://instagram.com/developer/ and in there you sill see a **register your application** button, and in there you will see a **create a new client**. You will have to then write a dummy application name, in this case **FanCrawl** and a dummy description. 

For the website and call back info please use:
```
http://localhost:3000
http://localhost:3000/auth/instagram/callback
```

Go on and complete the process. And you should be at this point be given something like this:


CLIENT INFO | &nbsp;
:---|---
CLIENT ID|	abc123efg456hij789klm...
CLIENT SECRET|	abc123efg456hij789klm...
WEBSITE URL|	http://localhost:3000
REDIRECT URI|	http://localhost:3000/auth/instagram/callback

Keep this page open for the next steps as you will need the Client ID and Client Secret.

####Local environmental variable implementation of client and secret key
Client ID and Client secret are precious information that you only want to keep to yourself. So we do not want those to be public or recorded on GitHub for others to see... Therefore to do so we have something called Environmental Variables that can live locally and on your server to!

We are going to implement 8 Environmental Variables. You will see that the `app/instagramUtils.js` file contains 8 of those as:
```
process.env.FANCRAWLCLIENTSECRET
process.env.FANCRAWLCLIENTID
process.env.FANCRAWLEMAIL
process.env.FANCRAWLEMAILPASS
process.env.INSURIREDIRECT
process.env.MYSQLPASSWORD
process.env.LOCALIP
process.env.SOCKETPATH
```
In terminal navigate to your user root folder by typing `cd ~` in there if you type `ls -a` you should be able to see a file called **.zshrc**

You can edit it using the following command `vi .zshrc` within terminal you should be able to see then content of the file and see something like:

```
#
# Executes commands at the start of an interactive session.
#
# Authors:
#   Sorin Ionescu <sorin.ionescu@gmail.com>
#

# Source Prezto.
if [[ -s "${ZDOTDIR:-$HOME}/.zprezto/init.zsh" ]]; then
  source "${ZDOTDIR:-$HOME}/.zprezto/init.zsh"
fi

# Customize to your needs...
```

Using your arrow keys if you go to the bottom of the bottom of the file, you will see that if you start typing nothing happen! In order to insert information press the <kbd>i</kbd> button of your keyboard. At this point you can edit the file.

And type in bellow everything:
```
export FANCRAWLCLIENTID=abc123efg456hij789klm...
export FANCRAWLCLIENTSECRET=abc123efg456hij789klm...
export FANCRAWLEMAIL='your@emailAddress.com'
export FANCRAWLEMAILPASS='yourEmailPassword'
export INSURIREDIRECT='http://localhost:3000/auth/instagram/callback'
export MYSQLPASSWORD='password_used_for_mysql'
export LOCALIP='127.0.0.1'
export LOCAL='LOCAL'
export SOCKETPATH='/tmp/mysql.sock'
```
Once you are done we need to escape the insert mode by pressing the <kbd>esc</kbd> key. Now to save the file press and hold <kbd>shift</kbd> and punch in twice <kbd>z</kbd> repeatedly and you should be back out of the file and into your terminal.

####Running FanCrawl locally
Now you are pretty much ready to roll!!!
Back in your terminal window, navigate back to your repo root folder. In there if you do an `ls` you should see a file called **server.js**, if so then if you run:
```
nodemon --watch views/css/ -e scss server.js
```
You should see something like:
```
The magic happens on port 3000
style.css overwritten
```
NOTE right now we are only watching for scss filetype changes in the folder views/css. Which means that every time you modify that file and save it will automatically restart nodemon server.js which is very neat if you are doing some mods!

If you do not see the message above then you are going to have to search for error messages as it could be pretty much anything.

If  you do see the proper message then open your browser and type http://localhost:3000

And you should have it!