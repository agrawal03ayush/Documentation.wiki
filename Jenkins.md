 

## Different Types of Jenkins CI/CD pipeline
### 1. Freestyle 
These projects are meant to orchestrate simple jobs for a project.
### 2. Pipeline
Pipeline project is better either to setup a CD pipeline or to define the deployment pipeline as code.

**In Pipeline we have 2 types of pipeline**

**1. Scripted Pipeline:** It is sequence of stages to perform CI/CD-related tasks that can be specified as code, enabling you to develop a pipeline script and add it to your code repository so you can version it. it uses groovy language to create a pipeline as a code. example:

**steps** 1. create job 
2. in configuration select pipeline script for scripted pipeline and write code
![sp1](https://user-images.githubusercontent.com/124283814/230870481-cd42dff1-98ab-41ed-806c-ed77c87f06a8.PNG)


**2. Declarative Pipeline:** It follows a relatively newer syntax. declarative way is designed to make it easier to develop and maintain your code by providing a more meaningful syntax.
       
![dp1](https://user-images.githubusercontent.com/124283814/230871939-f5f3afe2-052c-4280-8622-0dc4b9c43a6a.PNG)

## Jenkins_Home Directory
The Jenkins home directory contains all the details of your Jenkins server configuration, details that you configure in the Manage Jenkins screen. These configuration details are stored in the form of a set of XML files. also it contains plugins, job details, updates.






