Application logging:  
`$ tail –F /data/dhus-datahub/logs/scihub.log`   
Querying JVM process:   
`$ ps -efu dhus |grep java |grep -v grep `    
`dhus     32226 32223 99 May05 ?   1:59:34    java-   
XX:MaxPermSize=256m -Xms10g -Xmx24g […]`         
… all components of DHuS (Tomcat, HSQLDB, SolR,…) run in that single container process, spawning several threads 
Tools used in Operations to monitor systems resources:
* glances
* htop
