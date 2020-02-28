# Setup
Brief run-through of how to setup the application locally and, optionally, deploy it with a cloud platform (in this case Heroku). This is not a detailed step-by-step guide, it is a handy quick-start guide for you to get briefly started.

## Installing Eclipse
You can use your favorite IDE for this project but for those who want to replicate this project, [here](https://www.eclipse.org/downloads/packages/) is a link on how to donwload and install Eclipse EE.

## Installing Maven
[Here is a quick and easy guide to install Maven on windows](https://howtodoinjava.com/maven/how-to-install-maven-on-windows/)

## Setting up Spring Boot
[Quick start guide](https://start.spring.io/). Here you can initialize a Spring Boot application to your liking.
To match this application choose the following properties.
* Project: Maven
* Language: Java
* Spring Boot: 2.2.5

At the bottom of the page you can add your dependencies to your `pom.xml` file early on. If you don't want to do that you can add them later. When you are satisfied download the project and upload it to Eclipse.

Optionally if you are using Eclipse IDE you can install Spring Boot Tools through Eclipse marketplace.
[Here is a quick guide](https://www.eclipse.org/community/eclipse_newsletter/2018/february/springboot.php) on how to do that. After installing the tools you can now create a new Spring Boot project from within Eclipse.

### Setting up the dependencies
For the application to work as intended, a number of Maven dependencies needs to be specified in the `pom.xml` file. As mentioned earlier you can do this manually after initializing your Spring Boot application. The dependencies needed are dependent on your needs. But to replicate this specific application, copy the dependencies mention earlier in the [Introduction & Prerequisites](https://github.com/tillber/madev-recruitment-application/wiki/Introduction-&-Prerequisites) page.

### Setting up Thymeleaf
This is done by simply importing its dependency to the `pom.xml` file.
The dependencies can be either found [here](https://mvnrepository.com/artifact/org.thymeleaf) or in the [Introduction & Prerequisites](https://github.com/tillber/madev-recruitment-application/wiki/Introduction-&-Prerequisites) page.

## Heroku Cloud Platform
Set up an account on Heroku if you don't have one already. Connect your repository to Heroku and connect your database to it. This is done by adding, in this case, PostgreSQL as one of your application resources. When the resource is added, Heroku will provide unique credentials that makes it possible to connect to the database from your chosen database UI, ie SQL-Workbench.

A custom pipeline can be created for build, deploy, test etc. Note that some of the steps in the pipeline can cost money.

## PostgreSQL / SQL-Workbench
You should be able to use whatever database that fits you but in this case you only need to download and install [SQL-Workbench](https://www.sql-workbench.eu/manual/install.html#launcher-using) and [PostgreSQL Driver](https://jdbc.postgresql.org/).

When installed successfully, start SQL-Workbench and enter the credentials given from Heroku. Don't forget to chose the correct driver that you just installed! When this is done you should be connected to your database and edit it.
