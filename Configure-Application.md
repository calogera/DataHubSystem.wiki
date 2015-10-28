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
  
  
