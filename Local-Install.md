 - [Forking the repo](#forking-the-repo)
 - [Navigating in OSX terminal application](#navigating-in-osx-terminal-application)
 - [Cloning the repo](#cloning-the-repo)
 - [Installing the repo's dependencies](#installing-the-repos-dependencies)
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
CLIENT ID|	5a7b2fbbe5b948970765b1a780613b67
CLIENT SECRET|	b79ab6f451428aae878bf5884be50b3e
WEBSITE URL|	http://localhost:3000
REDIRECT URI|	http://localhost:3000/auth/instagram/callback

Keep this page open for the next steps as you will need the Client ID and Client Secret.

####Local environmental variable implementation of client and secret key
Client ID and Client secret are precious information that you only want to keep to yourself. So we do not want those to be public or recorded on GitHub for others to see... Therefore to do so we have something called Environmental Variables that can live locally and on your server to!

We are going to implement 5 Environmental Variables. You will see that the `app/instagramUtils.js` file contains 5 of those as:
```
process.env.FANCRAWLCLIENTSECRET
process.env.FANCRAWLCLIENTID
process.env.INSURIREDIRECT
process.env.MYSQLPASSWORD
process.env.LOCALIP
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
export FANCRAWLCLIENTID=5a7b2fbbe5b948970765b1a780613b67
export FANCRAWLCLIENTSECRET=b79ab6f451428aae878bf5884be50b3e
export INSURIREDIRECT='http://localhost:3000/auth/instagram/callback'
export MYSQLPASSWORD='password_used_for_mysql'
export LOCALIP='127.0.0.1'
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