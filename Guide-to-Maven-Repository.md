## 1. Overview
A maven repository is a directory of packaged JAR files with _pom.xml_ file. Maven searches for dependencies in the repositories. There are 3 types of maven repository:

* Local Repository
* Central Repository
* Remote Repository
1. Local Repository – Folder location on the local Dev machine
2. Central Repository – Repository provided by Maven community
3. Remote Repository – Organization owned custom repository

Maven searches for the dependencies in the following order:
```
Local repository -> Central repository -> Remote repository.
```
diagram here

In simple worlds, when we run a Maven build, all the dependencies of our project (_jars, plugin jars, other artifacts_) are all stored locally for later use.

## 2. Types of Maven Repository
### 2.1. The Local Repository
The local repository of Maven is a folder location on the developer’s machine, where all the project artifacts are stored locally.

When maven build is executed, Maven automatically downloads all the dependency jars into the local repository.

Usually, this folder is named .m2.

Here’s where the default path to this folder is – based on OS:

* Windows: C:\Users\<User_Name>\.m2
* Linux: /home/<User_Name>/.m2
* Mac: /Users/<user_name>/.m2

And of course, for both on Linux or Mac:

* Linux/Mac: ~/.m2

**How to update the location of Local Repository?**

We can change the location of maven local repository by changing the settings.xml file. It is located in _MAVEN_HOME/conf/settings.xml_, for example _E:\apache-maven-3.1.1\conf\settings.xml_.

Let's see the default code of the _settings.xml_ file.

settings.xml
```xml
...  
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"   
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"   
   xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">  
  <!-- localRepository  
   | The path to the local repository maven will use to store artifacts.  
   |  
   | Default: ${user.home}/.m2/repository  
  <localRepository>/path/to/local/repo</localRepository>  
  -->  
  
...  
</settings> 
``` 
Now change the path to local repository. After changing the path of local repository, it will look like this:

settings.xml
```xml
...  
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"   
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"   
   xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">  
   <localRepository>e:/mavenlocalrepository</localRepository>  
    
...  
</settings>  
```
As you can see, now the path of the local repository is e:_/mavenlocalrepository_.

### 2.2 Maven Central Repository
Maven central repository is located on the web. It has been created by the apache maven community itself.

The path the of the central repository is [http://repo1.maven.org/maven2/](http://repo1.maven.org/maven2/).

The central repository contains a lot of common libraries that can be viewed by this url http://search.maven.org/#browse.

### 2.3 Maven Remote Repository
Maven remote repository is located on the web. Most of libraries can be missing from the central repository such as JBoss library etc, so we need to define remote repository in pom.xml file.

Let's see the code to add the JUnit library in pom.xml file.

pom.xml
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"   
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0   
http://maven.apache.org/xsd/maven-4.0.0.xsd">  
  
  <modelVersion>4.0.0</modelVersion>  
  
  <groupId>com.javatpoint.application1</groupId>  
  <artifactId>my-application1</artifactId>  
  <version>1.0</version>  
  <packaging>jar</packaging>  
  
  <name>Maven Quick Start Archetype</name>  
  <url>http://maven.apache.org</url>  
  
  <dependencies>  
    <dependency>  
      <groupId>junit</groupId>  
      <artifactId>junit</artifactId>  
      <version>4.8.2</version>  
      <scope>test</scope>  
    </dependency>  
  </dependencies>  
  
</project>  
```
You can search any repository from Maven official website mvnrepository.com.

## 3. Conclusion
In this quick tutorial we had a look on the Maven local repository,central repository and remote repository.