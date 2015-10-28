
## First time installation
### Create User and Group
Being root, create the dhus user account and user private group:      
`$ sudo useradd -r [-m <homedir>] -s /bin/bash dhus`

The -r switch allows adding it as system user, not obliged to comply with normal policies (such as password expiry period, for example)
Use the –m switch to (optionally) create a home directory on local disks.

### Prepare Software Package   
Installation package is a Unix “shell archive” file, which is a particular flavor of tar file that also contains the script used to install product. So everything is contained in one single .shar file, that should be executed as a Unix script.   
Place the file inside, for example, /tmp directory... 
... and make it executable:

`$ chown dhus:dhus /tmp/dhus-software-0.4.3.2-distribution.shar`   
`$ chmod u+x /tmp/dhus-software-0.4.3.2-distribution.shar`
### Create install directory and links   
`$ cd /data`    
`$ mkdir dhus-0.4.3.2`   
`$ ln –s dhus-0.4.3.2 dhus-datahub`   
`$ mkdir -p /data-archive/data-local`   
`$ mkdir -p /data-archive/var/incoming`  
`$ mkdir –p /data/dhus-datahub/logs`  

Ensure that directories are owned by dhus user:   
`$ sudo chown -R dhus:dhus /data/dhus-0.4.3.2 \`   
    `/data-archive/var /data/dhus-datahub \`   
    `/data-archive/data-local`   
### Run installation package   
Being dhus user, run installation script from /data/dhus-datahub directory:   
`$ su – dhus`   
`$ cd /data/dhus-datahub`   
`$ /tmp/dhus-software-0.4.3.2-distribution.shar`    
Confirm `[/data/dhus-datahub] `installation directory and let the script install the package.   
### Directory Layout   
`data/dhus-datahub -> /data/dhus-0.4.3.2`   
      `./etc/`   
      `./lib/`   
      `./logs/`   
      `./data-local/ `(reconfigured to reside inside /data-archive/)     
      `./var/`
           `./database/`   
           `./solr/`   
           `./tomcat/`   
           `./dump/`   
           `./incoming/ `(reconfigured to reside inside /data-archive/)   
It’s  advisable that directories containing products should reside in the `/data-archive/` dedicated file system.      

  






