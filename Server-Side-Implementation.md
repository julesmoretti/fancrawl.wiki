 - [Log in and changing password](#log-in-and-changing-password)
 - [Setting up server side gitHub workflow](#setting-up-server-side-github-workflow)
 - [Creating a repo directory on the server](#creating-a-repo-directory-on-the-server)
 - [Creating a hook to automatically deploy from server to server www directory](#creating-a-hook-to-automatically-deploy-from-server-to-server-www-directory)
 - [Local machine set up to push to the server](#local-machine-set-up-to-push-to-the-server)
 - [Server side dependency installation](#server-side-dependency-installation)
 - [Server side environment variables](#server-side-environment-variables)
 - [HTTP server addressing](#http-server-addressing)
 - [Getting Node.JS to keep on going](#getting-nodejs-to-keep-on-going)

---
Using Digital Ocean as your physical server host, you can set up to run simultaneously to run your express server, databases and multiple websites all in one droplet!

Sign up online through [digitalocean.com](http://www.digitalocean.com "Digital Ocean")

Some advantages to using Digital Ocean Server's:

- SSD drives for fast read and write
- Multiple locations around the world
- Clean UI

##Log in and changing password
To log into your droplet simply run in terminal `ssh root@123.45.67.89` and punch in the password that they emailed you. Then to change your password run while in ssh `passwd` and punch in a new password. 


##Setting up server side gitHub workflow
The following steps will allow you to push your GitHub project from your local machine straight to the server.

This is a summary from: [How To Set Up Automatic Deployment with Git with a VPS](https://www.digitalocean.com/community/tutorials/how-to-set-up-automatic-deployment-with-git-with-a-vps)

After setting up your droplet. Make sure to SSH into your droplet.

In Terminal of your local machine:
```
ssh root@123.45.67.89
```
*Make sure to have your root password handy too*

---
####Creating a repo directory on the server
Before you can use git commands on your server you will need to install git on Hiruku using:
```
apt-get update
apt-get install git
```
Once you have done so you can follow the next steps
```
cd /var
mkdir repo && cd repo
mkdir fancrawl.git && cd fancrawl.git
git init --bare
```

####Creating a hook to automatically deploy from server to server www directory
```
cd hooks
cat > post-receive
```
your nor editing the file **post-receive**
```
#!/bin/sh
git --work-tree=/var/www/fancrawl.io --git-dir=/var/repo/fancrawl.git checkout -f
```
Once you are done press <kbd>control</kbd> + <kbd>d</kbd> to save. Then the following command sets up the correct permissions.
```
chmod +x post-receive
```
Also we will need to make a directory for the www pages so run the following:
```
cd /var/
mkdir www && cd www
mkdir fancrawl.io
```
You should be ready for the next steps

---
##Local machine set up to push to the server 
Still within your terminal while still ssh'ing to your server, type the following to get back to your terminal local access.

```
exit
```

If needed create a new repo by doing the following:
```
cd /my/workspace
mkdir project && cd project
git init
```

otherwise navigate to a repo you want to push to your server and add this:

```
git remote add live ssh://root@123.45.67.89/var/repo/fancrawl.git
```
From now on you can simply run the following commend to deploy to your server.
```
git push live master
```
And your done it should be on your server!

---
##Server side dependency installation
Your server currently has a git repo that has pushed to your www folder the repo files over, but none of the dependencies are there.

In order to get the dependencies to be deployed you will need to install npm by running the following command:
```
apt-get install npm
apt-get install node
apt-get install nodejs
apt-get install nodejs-legacy
```
Once npm has been successfully installed in **/var/www/fancrawl.io** folder run the following command:
```
npm i
```

At this point all dependencies that is npm related should be installed

---
##Server side environment variables
Still on your server, type in:
```
vi /etc/environment
```
You are now editing the environment file. To edit the text press **i** key and add the relevant variables for exemple:

```
FANCRAWLCLIENTID=abc123efg456hij789klm...
FANCRAWLCLIENTSECRET=abc123efg456hij789klm...
INSURIREDIRECT='http://your_domain/auth/instagram/callback'
MYSQLPASSWORD='password_used_for_mysql'
LOCALIP='127.0.0.1'
PORT=1234
```
Once you are done press <kbd>esc</kbd> key and <kbd>shift</kbd> + <kbd>z</kbd> twice to get back out of the file.

Once you have done so reinitiate the file by running:
```
source /etc/environment
```
You can then test to see if your environmental variable files are working by typing:
```
echo $FANCRAWLCLIENTID
```
*To get: abc123efg456hij789klm...*

```
echo $FANCRAWLCLIENTSECRET
```
*To get: abc123efg456hij789klm...*
```
echo $INSURIREDIRECT
```
*To get: 'http://somecallback/auth/instagram/callback'*
```
echo $PORT
```
*To get: 1234*

If you do get these results then you have successfully set up your environmental variables.

---

##HTTP server addressing

Install on the server:
```
apt-get install nginx
```
And then:
```
sudo service nginx start
```
Now if you go to the server IP address you should see an Nginx landing page. In order to point Nginx to your local server we must do the following configurations.

Set up a domain.

```
cd /etc/nginx/sites-available/
```
Then in the directory you will see using the `ls` command a default file. Copy it and rename in the same directory but as **fancrawl.io** using:
```
cp -i default fancrawl.io
```
Then edit the file using:
```
vi fancrawl.io
```
Once in there hit the <kbd>i</kbd> key to insert text or prior to doing so you can press twice <kbd>d</kbd> key to delete row, and <kbd>u</kbd> to undo. And make sure the file looks like this:
```
# You may add here your
# server {
#       ...
# }
# statements for each of your virtual hosts to this file

##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# http://wiki.nginx.org/Pitfalls
# http://wiki.nginx.org/QuickStart
# http://wiki.nginx.org/Configuration
#
# Generally, you will want to move this file somewhere, and start with a clean
# file but keep this around for reference. Or just disable in sites-enabled.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

server {
        listen 80;
        server_name fancrawl.io;
        access_log /var/log/nginx/fancrawl.io.access.log;
        location / {
                proxy_pass http://127.0.0.1:9000;
        }
}
```
You will see that we create a log file **/var/log/nginx/fancrawl.io.access.log** that keeps track of nginx interactions.

If you ever need to clear the content of this file just run:
```
> /var/log/nginx/fancrawl.io.access.log
```

Now there is one last step to point to the right directory.

Navigate to:
```
cd /etc/nginx/sites-enabled/
```
The following command will create an alias over to the file you created above. Followed by removing the default alias and rebooting your server.
```
ln -s /etc/nginx/sites-available/fancrawl.io /etc/nginx/sites-enabled/fancrawl.io
rm default
reboot
```
You will get kicked off your server, so log back into it and navigate to **/var/www/fancrawl.io/**. Once there run the following command to start your node server
```
nodejs server.js
```
You should see the server starting successfully on port whatever configured...
Then to validate, go to your IP address on a browser to see FanCrawl in action.

To stop the server from running and to be able to run the next steps use <kbd>control</kbd> + <kbd>c</kbd>

---
##Getting Node.JS to keep on going

Install first NVM (Node Version Manager)
```
sudo apt-get update
sudo apt-get install build-essential libssl-dev
curl https://raw.githubusercontent.com/creationix/nvm/v0.7.0/install.sh | sh
source ~/.profile
```
Then to check which version is available run `nvm ls-remote`.
To install and use the latest version run:
```
nvm install 0.11.13
nvm use 0.11.13
```
And you can always check the version currently used by using `node -v` or if you need to list the various nodes run `nvm ls`

Then when you have the latest version of NodeJS, lets install [PM2](https://github.com/Unitech/pm2#a9 "Process Manager 2 - Official Website") to keep NodeJS going if it crashes or gets updated by restarting the server (Nice tutorial can be found [here](http://devo.ps/blog/goodbye-node-forever-hello-pm2/ "Goodbye node forever, hello PM2!")). To do so use the following command to install it:

```
npm install -g pm2
```
Once installed navigate to the server directory in our case `/var/www/fancrawl.io` and run:
```
pm2 start server.js --watch -i max
```
This should start your server and keep it going while watching for changes from GitHub.

There are a few things you can do at this point to monitor what is going on such as:
```
pm2 list
```
Or to see it live use:
```
$ pm2 monit
```
And you should be good to go!

---