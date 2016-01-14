## How to build the DHuS Project
### Important Recommendation   
_Maven repository configuration_  
We suggest to copy the settings.xml file in your maven local repository:  
  
```sh
~/.m2
```
#### settings.xml file 
```xml
<settings
    xmlns="http://maven.apache.org/POM/4.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
    http://maven.apache.org/xsd/settings-1.0.0.xsd">
		<mirrors>
			<mirror>
				<id>osf-public</id>
				<mirrorOf>*</mirrorOf>
				<url>https://copernicus.serco.eu/repository/nexus/content/groups/public/</url>
            </mirror>
            <mirror>
				<id>osf-releases</id>
                <mirrorOf>*</mirrorOf>
                <url>https://copernicus.serco.eu/repository/nexus/content/repositories/public-releases-repository/</url>
            </mirror>
		</mirrors>
</settings>
```




### Via IDE (IntellijIdea example):  
The first time you need to setup the build configuration as follows and as illustrated in the figures below:  
1.Select Run tab, select “Edit configurations”  
2.Select Default on the left Panel  
3.Select Maven  
4.Select Parameter tab on the right panel and set:  
a.Working directory: your working directory.  
b.Command line: insert :
```sh 
-Dmaven.test.skip=true clean package  
```  
5.Select General tab on the right panel and set:  
a.Maven Home Directory: insert the apache maven directory path: i.e. C:\ProgramFiles\apache-maven-3.2.5  
6.Click Apply button and OK.    
Then to build the DHuS you can simply:    
7.Select Build Tab, Make Project.  

***
### Command line build
#### Build modules 
```sh
$ mvn clean package
```

#### Build distribution package
```sh
$ mvn -Psoftware clean package
```

#### Build distribution package skipping tests
```sh
$ mvn -Dmaven.test.skip=true -Psoftware clean package
```

#### Build folder location
```sh
<source_code_path>/distribution/software/target
```

#### Automatic installator package
```sh
<source_code_path>/distribution/software/target/
```

#### Distribution zip package
```sh
<source_code_path>/distribution/software/target/
```