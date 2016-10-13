Welcome to the saltstack!


**For Ubuntu 14.04**

**1. Run the following command to import the SaltStack repository key:**

`wget -O - https://repo.saltstack.com/apt/ubuntu/14.04/amd64/2016.3/SALTSTACK-GPG-KEY.pub | sudo apt-key add -`

**2. Add Repo to sources**

`sudo vim /etc/apt/sources.list.d/saltstack.list`

copy & paste: `deb http://repo.saltstack.com/apt/ubuntu/14.04/amd64/2016.3 trusty main`

**3. Install required Saltstack components**

`sudo apt-get install salt-master`

`sudo apt-get install salt-minion`

`sudo apt-get install salt-ssh`

`sudo apt-get install salt-syndic`

`sudo apt-get install salt-cloud`

`sudo apt-get install salt-api`

Reference Link : [salt repo](https://repo.saltstack.com/#ubuntu)