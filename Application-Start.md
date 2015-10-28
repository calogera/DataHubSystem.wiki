Being dhus user, start the application:   
`$ cd /data/dhus-datahub`   
`$ nohup /bin/bash start.sh &> /dev/null &`    
Make sure that, from different hosts, services can be accessed with the following URLs:   
`http://<ip-address>:8081 `   
`ftp://<ip-address>:2121`      

As far as root default password is written clear text in `dhus.xml `file but then it’s stored encrypted in DHuS Database, it’s highly advisable to change it at first login.   
Connect to DHuS service URL, using `root/password` default credentials, and change password in:   
Management -> System->Root Configuration      

***
 Apply workaround for new DB in DHuS V.0.4.3-2 (optional)     
Due to a bug in releases prior to 0.4.3-2, to start DHuS for the first time with an empty database, it needs to be run with the following configuration settings in` dhus.xml` file:   
`<entry key="data.access.public">false</entry>`   
When DHuS is up and running (with new empty database), change the same setting to:   
`<entry key="data.access.public">true</entry>`   
and stop/start DHuS, if the dataset needs to be public.     