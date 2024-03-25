- [Using the library](#using-the-library)
- [Creating a new project](#creating-a-new-project)

## Using the library

You must use the following dependency in your TestNG project to get access to all GingerSpec library functionality

```xml
<dependency>
    <groupId>com.github.privaliatech</groupId>
    <artifactId>gingerspec</artifactId>
    <version>2.2.10</version>
</dependency>
``` 
> Take a look at the latest version of GingerSpec in the [maven central repository](https://mvnrepository.com/artifact/com.github.privaliatech/gingerspec)

## Creating a new project

However, we **strongly suggest** make use of the special [maven archetype](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html#:~:text=In%20short%2C%20Archetype%20is%20a,means%20of%20generating%20Maven%20projects.) for GingerSpec based projects: [gingerspec-starter](https://github.com/PrivaliaTech/gingerspec-starter). Just run the following command in your terminal (replace the values for groupId, version and artifactId as needed)

```bash
mvn archetype:generate \
  -DarchetypeGroupId=com.github.privaliatech \
  -DarchetypeArtifactId=gingerspec-starter \
  -DgroupId=eu.vptech \
  -Dversion=1.0-SNAPSHOT \
  -DartifactId=myproject
``` 

> Windows users: If you're on a windows terminal and the above command is not working, try putting the values between double quotes (""), it seems that depending on the terminal emulator, Windows does not correctly understand the JVM variables as -Dkey=value
> ```bash
> mvn -U archetype:generate -DarchetypeGroupId="com.github.privaliatech" -DarchetypeArtifactId="gingerspec-starter" -DgroupId="eu.vptech" -Dversion="1.0-SNAPSHOT" -DartifactId="myproject"
> ``` 

After downloading some dependencies, the system will ask you to input some parameters to help you configure your project:

![Creating a project using gingerspec-starter](resources/creating-a-new-project.png)

* **groupId**: Refers to the internal name of the root packages in the project. Normally, for java projects, this name corresponds with the domain name of your organization, so here you can for example use "eu.vptech" (without quotes)

* **artifactId**: Refers to the name of the project and folder where your project will be created. My recommendation is to simply input a name that describes your project, for example, "mytestproject" (without quotes). A new folder will be created with this name.

* **version**: Version of your project. By default, if you just press enter, it will be assigned a default value of 1.0-SNAPSHOT.

> **Important!**
> for the above-mentioned variables, avoid using "-" or any other symbol like "#,$∞,&,/,_" etc. Use Camel-case naming convention


After the process finishes, it will create a folder with the name you provided as artifactId, and inside that folder a brand new java project ready to be executed 👍 

You can now proceed to open your project in your favorite IDE (We recommend you take some time to read the documentation [here](https://github.com/veepee-oss/gingerspec/wiki/Setting-up-your-IDE)), and also read the [Structure of a Gingerspec based project](https://github.com/veepee-oss/gingerspec/wiki/Structure-of-a-Gingerspec-based-project) documentation to get a better understanding of all the files and project structure.
