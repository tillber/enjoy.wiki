# Setup
Brief run-through of how to setup the application locally and, optionally, deploy it with a cloud platform (in this case Heroku). This is not a detailed step-by-step guide, it is a handy quick-start guide for you to get started.

## Installing Maven
[Here is a quick and easy guide to install Maven on windows](https://howtodoinjava.com/maven/how-to-install-maven-on-windows/)

## Setting up Spring Boot
[Quick start guide](https://start.spring.io/). Here you can initialize a Spring Boot application to your liking.
To match this application choose the following properties.
* Project: Maven
* Language: Java
* Spring Boot: 2.2.5
At the bottom of the page you can add your dependencies to your `pom.xml` file early on. If you don't want to do that you can add them later.

### Setting up the dependencies
For the application to work as inteded, a number of Maven dependencies needs to be specified in the `pom.xml` file. As mentioned earlier you can do this manually

