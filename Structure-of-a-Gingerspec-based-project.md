If you followed the instructions for creating a new Gingerspec-based project as described [here](https://github.com/veepee-oss/gingerspec/wiki/Getting-started#creating-a-new-project) you will be presented with the following folder structure:

(For this example, let's assume groupId=eu.vptech, artifactId=mytestproject where the variables used when creating the project as described [here](https://github.com/veepee-oss/gingerspec/wiki/Getting-started#creating-a-new-project)) (default values for package and version)

![GingerSpec project structure](resources/gingerspec_project_structure.png)


## A - The glue code
This package contains classes that are the "glue" code of your application. In cucumber, glue code is the code that interacts directly with your application. Typically, glue code is the [steps definitions](https://cucumber.io/docs/cucumber/step-definitions/) (the actual java code that is executed behind each step), but it can also contain [cucumber hooks](https://cucumber.io/docs/cucumber/api/#hooks). GingerSpec contains a lot of [ready-to-use gherkin steps](https://github.com/veepee-oss/gingerspec/wiki/Gherkin-steps), but there might be cases when you need to implement your own logic or create your own steps to use in your feature files (check the examples already provided). Noticed that this class is included in the "glue" parameters in the ‘@CucumberOptions’ annotation of the [Runner classes](#b---runner-classes) (check section B for more info). You can create as many classes with step definitions as you like and [cucumber hooks](https://cucumber.io/docs/cucumber/api/#hooks) here.

## B - Runner classes
This is the default location of the [TestNG](https://testng.org/doc/) runner classes (GingerSpec uses TestNG for test execution in the background). These files define the location of the step definition classes and provide all the metadata information required for test execution. These classes are annotated with ‘@CucumberOptions’ annotation to define the location of feature files, step definitions ("[glue code](#a---the-glue-code)"), what reporting integrations to use, etc. You can name these classes any way you want, however, it is **strongly recommended to include the "IT" suffix at the end, so GingerSpec can recognize that these are classes that contain integration tests**. Check how this annotation is used in [these](https://cucumber.io/docs/cucumber/api/) examples and all the different configuration options [here](https://cucumber.io/docs/cucumber/api/?sbsearch=CucumberOptions).

## C - Environment-dependent variables
You can use these files to store environment-dependable variables. For example, the URL of a particular server is different for production/uat/preproduction environments. For more information about this, check [using environment dependent variables](https://github.com/veepee-oss/gingerspec/wiki/Gherkin-variables#using-environment-dependent-variables).

## D - Feature files
These are the [feature files](https://cucumber.io/docs/gherkin/reference/) of cucumber that contain all the scenarios/steps to be executed. GingerSpec already provides a lot of [ready-to-use steps](https://github.com/veepee-oss/gingerspec/wiki/Gherkin-steps) for many technologies (you can get a list of ALL the steps contained in GingerSpec by looking at the library's [javadoc](https://javadoc.io/doc/com.github.privaliatech/gingerspec/latest/). Remember that you can also create your own step definitions (check section [A](#a---the-glue-code)). 

## E - Schemas folder
The schemas folder is used to store any other important information necessary for the tests. For example, you can store in a json file the content of a POST body request, and later, in your tests do something like "When I send a 'POST' request to '/posts' based on 'schemas/mytestdata.json' as 'json'". You can also store any other type of file that is needed for your tests here.

## F - Gitlab CI file
This file is a configuration file to make your tests run on the [gitlab CI pipeline](https://docs.gitlab.com/ee/ci/pipelines/). The file is well documented and provides some ready-to-use examples.

## G - Changelog file
This is a template for a changelog file. Whenever you make changes to your application, you can use this file to list the changes between versions, in that way, the users of your app can have an idea of when certain change was introduced and why.

## H - POM file
[XML file](https://maven.apache.org/pom.html) that contains information about the project and configuration details used by [Maven](https://maven.apache.org/what-is-maven.html) to build the project. In case you need to use any special dependency for your project or external library, it must be added here.

## I - Project README file. 
All projects are created with a template README file. Use it to provide information about your project, what it does, what's its purpose, and how to execute your tests. *Keep your README file updated!*.