How I Got Node.js app build on c9 environment running On A Linux Instance Using Amazon EC2

AWS - 
	
Using EC2 Virtual Server - 
	Create virtual server and launch it - Create private key .pem
	Using puttygen.exe generate private key .ppk.
	Connect machine using putty. In configure under authorise tab. Select private key.This does not ask for password while connecting server.
	Username: ec2-user@ec2-54-183-245-10.us-west-1.compute.amazonaws.com
	
	Install nodejs - Download binaries.
	Transfer to aws server using WinSCP
	extract package - tar xzf noe.tgz
	Run this command and then also add it to your .bashrc:

export PATH="$PATH:(your install dir)/(node dir)/bin"
And update npm (only once, don't add to .bashrc):	
npm install -g npm

Install MongoDb:
Create a /etc/yum.repos.d/mongodb-org-3.0.repo file so that you can install MongoDB directly, using yum.
	Use the following repository file:
	
	[mongodb-org-3.0]
	name=MongoDB Repository
	baseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.0/x86_64/
	gpgcheck=0
	enabled=1
	
Create collection and load tables by connecting mongo instance.

Transfer nodejs app from dev machine to EC2 server using WinSCP.
Do not transfer node_modules folder. Keep package.json updated.

From root folder of app run command : 

npm update package.json

This will update all node modules.

From EC2 Dashboard. Select EC2 instance and go to Security Groups.
Select the instance.
From inbound traffic tab - Click Edit and Select HTTP type with port 80 default.and create one custom tcp rule with port
range 3000 (same needs to be specified in nodejs script to start server).

Port forward any request to port 80 to port 3000

iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to 3000

Now run node server.js and browse through the public DNS url specified in AWS EC2 to connect to app
-------------------------------------------------------------------------------------------

Source  : https://www.bennadel.com/blog/2321-how-i-got-node-js-running-on-a-linux-micro-instance-using-amazon-ec2.htm	
#export PATH="$PATH:/home/ec2-user/node-v6.9.1-linux-x64/bin"
