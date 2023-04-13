##  What is Jenkins?

Jenkins is an open source automation server. It helps automate the parts of software development related to building, testing, and deploying, facilitating continuous integration and continuous delivery.

As a Continuous Integration tool, Jenkins allows seamless, ongoing development, testing, and deployment of newly created code. Continuous Integration is a process wherein developers commit changes to source code from a shared repository, and all the changes to the source code are built continuously. This can occur multiple times daily. Each commit is continuously monitored by the CI Server, increasing the efficiency of code builds and verification. This removes the testers' burdens, permitting quicker integration and fewer wasted resources.

##  Why Jenkins?

Jenkins is one of the top DevOps tools because it is free, open-source and modular, and can integrate with pretty much every other DevOps tool out there. There are over a thousand plugins that you can use to extend Jenkins’ capabilities and make it more user-specific. 

Jenkins offers many attractive features for developers:
* Easy Installation
* Easy Configuration
* Available Plugins
* Extensible
* Easy Distribution
* Free Open Source

##  Where Jenkins?

Jenkins is used where we need to build and test your product continuously, so developers can continuously integrate changes into the build.
It is used where organizations need to accelerate the software development process through automation. Jenkins integrates development life-cycle processes of all kinds, including build, document, test, package, stage, deploy, static analysis, and much more.
Jenkins has been a key enabling technology that is increasingly helping DevOps practices gain widespread adoption in many organizations around the world.





 ## Pipeline
 
pipeline is series or collection of jobs/events which are linked together in a proper sequence which will help to build cicd pipeline.

A pipeline has an extensible automation server for creating simple or even complex delivery pipeline.

![image](https://user-images.githubusercontent.com/128334064/231356162-2b286ebd-83f8-4211-8039-af5b4a0ef703.png)

### Jenkins pipeline stages

It contains a collection of states such as build, deploy, test and release. These jobs or events are interlinked with each other. 

Every state has its jobs, which work in a sequence called a continuous delivery pipeline.

Jenkins multiple stages pipeline :

pipeline {

    agent any

    stages {

        stage('build') {

            steps{

                echo "Building"

                   }

             }

         stage('deploy'){
                
               steps{
                   
                    echo " deploying"

                   }

             }


      }

}




## Different Types of Jenkins CI/CD pipeline
### 1. Freestyle 
These projects are meant to orchestrate simple jobs for a project.
### 2. Pipeline
Pipeline project is better either to setup a CD pipeline or to define the deployment pipeline as code.

**In Pipeline we have 2 types of pipeline**

**1. Scripted Pipeline:** It is sequence of stages to perform CI/CD-related tasks that can be specified as code, enabling you to develop a pipeline script and add it to your code repository so you can version it. it uses groovy language to create a pipeline as a code. example:

**Steps 1:** Create job and in configuration select pipeline script for scripted pipeline and write code
![image](https://user-images.githubusercontent.com/124283814/231182459-869205c5-23c2-4abd-8764-77fde5b64d19.png)


**2. Declarative Pipeline:** It follows a relatively newer syntax. declarative way is designed to make it easier to develop and maintain your code by providing a more meaningful syntax.
       
![image](https://user-images.githubusercontent.com/124283814/231182868-e9e84436-fb59-4970-a2d2-c0d6e7eff21a.png)

## Jenkins_Home Directory
The Jenkins home directory contains all the details of your Jenkins server configuration, details that you configure in the Manage Jenkins screen. These configuration details are stored in the form of a set of XML files. also it contains plugins, job details, updates.

![image](https://user-images.githubusercontent.com/124283814/231183995-c7d92d72-3de8-4ac8-8fe0-629a51b932c1.png)









