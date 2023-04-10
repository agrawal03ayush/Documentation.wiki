# Different Types of Jenkins CI/CD pipeline
### 1. Freestyle 
These projects are meant to orchestrate simple jobs for a project.
### 2. Pipeline
Pipeline project is better either to setup a CD pipeline or to define the deployment pipeline as code.

**In Pipeline we have 2 types of pipeline**

**1. Scripted Pipeline:** It is sequence of stages to perform CI/CD-related tasks that can be specified as code, enabling you to develop a pipeline script and add it to your code repository so you can version it. it uses groovy language to create a pipeline as a code. example:

      node{
       stage('build'){
            echo 'this is build stage'
          }
       stage('Test'){
            echo 'this is test stage'
          }
**2. Declarative Pipeline:** It follows a relatively newer syntax. declarative way is designed to make it easier to develop and maintain your code by providing a more meaningful syntax

