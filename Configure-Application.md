Most of the settings can be changed in the file:   
`/data/dhus-datahub/etc/dhus.xml`
Products directories can be configured using the following settings:   
`<archive path="/data-archive/data-local">`   
`<incoming path="/data-archive/var/incoming" maxFileNo="255"/>`   

The maxFileNo parameter specifies the number of maximum subfolders of each stage of the `var/incoming archive tree.` 
Settings that need major attention:  
`<administrator password="password" name="root"/>`    
This is the default password creation, this setting is only used once at first start of DHuS, password needs to be changed within application itself.   
`<processing queueCapacity="50000" maxPoolSize="20" corePoolSize="12"/>`   
These settings should be changed according to the physical characteristics of the host running the application   
`<server port="8081" host="localhost" protocol="http">`   
Defines the port where the application is listening   
`<messaging … >`   
These settings are used to configure the ability of the application to send email messages to users.     
The script `/data/dhus-datahub/start.sh `contains the JVM start command.     
  `java -XX:MaxPermSize=256m -Xms10g -Xmx24g`     
-XX:MaxPermSize=<nn>  : size of the area where class files are kept.    
-Xms<nn> : initial memory allocation pool for JVM    
-Xmx<nn>  : maximum memory allocation pool size for JVM    
 `-XX:+UseConcMarkSweepGC -XX:+CMSIncrementalMode`    
 `-DArchive.check=false`      
`-DArchive.forceReindex=false`      
DArchive.check=true|false :
force, at each start, archive check in DB for missing files in the Archive tree, this task can also be scheduled in the cron section of `etc/dhus.xml`   
-DArchive.forceReindex=true|false
Force re-indexing of DB by cross checking products in the Archive tree.         
     `-DArchive.incoming.relocate=false`    
     `-DArchive.incoming.relocate.path=/path/to/relocation`    
     `-Duser.timezone=UTC`    
     `-Dcom.sun.media.jai.disableMediaLib=true`    
     `-Dsun.zip.disableMemoryMapping=true`    
     `-cp "etc:lib/*" fr.gael.dhus.DHuS   `     
[BEWARE: do not touch other options unless you are completely aware of what you are doing, there may be concrete risks of loosing data in the archive tree].   
Review also the configuration file `etc/log4j2.xml` to setup logging in the proper directory.
Once you make sure that all parameters are set correctly, allow `start.sh `script to be executable, from dhus user:   
`$ chmod ug+x start.sh`   
... and we are ready to start DHuS!
   
