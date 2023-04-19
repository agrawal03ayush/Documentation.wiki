## Jenkins Build Triggers:

These are the most common Jenkins build triggers:

* Trigger builds remotely

* Build after other projects are built

* Build periodically

* Poll SCM

* GitHub hook trigger for GITScm polling

### Trigger Build Remotely

If you want to trigger your project built from anywhere anytime then you should select Trigger builds remotely option from the build triggers.

You’ll need to provide an authorization token in the form of a string so that only those who know it would be able to remotely trigger this project’s builds. 

predefined URL to trigger build remotely: 

![image](https://user-images.githubusercontent.com/128334064/231080341-a8562d63-e535-439b-a618-77c20f2f7269.png)

Examples:

### Build after other projects are built:

A new build will be triggered for this project just after other builds are finished.

There are three options under this,

1. Trigger only if the build is stable : A build is stable if it was built successfully and no publisher reports it as unstable

2. Trigger even if the build is unstable: A build is unstable if it was built successfully and one or more publishers report it unstable

3. Trigger even if the build fails

### Build periodically:

In the build periodically option, we need to give a proper format of time during which we need to build our job.

This field follows the syntax of cron , each line consists of 5 fields separated by TAB or whitespace:

![image](https://user-images.githubusercontent.com/128334064/231117282-ccd1e2a9-ed1f-4a7f-b168-93d9e94bac29.png)

Minutes within the hour (0–59)

HOUR	The hour of the day (0–23)

DOM	The day of the month (1–31)

MONTH	The month (1–12)

DOW	The day of the week (0–7) where 0 and 7 are Sunday.


### Poll SCM:

Poll SCM option is almost similar to the build periodically option. Here also, we can give the timer but the difference is that build will only 

be executed when any code changes will be detected during that time duration.

### GitHub hook trigger for GITScm polling

GitHub webhooks in Jenkins is used to trigger our build whenever a developer commits something on the master branch.

Let’s see how to add build a Webhook in GitHub and then add this webhook in Jenkins.

Steps:-

* Go to the project repository.

* Go to settings on the right corner.

* Click on webhooks.

* Click Add webhooks.

* Write the Payload URL

![image](https://user-images.githubusercontent.com/128334064/232948981-ff968427-2243-467f-9821-2715f79813ca.png)

Now go to Jenkins Pipeline and select GitHub hook trigger for GITScm polling.

![image](https://user-images.githubusercontent.com/128334064/232949054-25f05f54-0b6f-450e-96b9-b164ad4e7266.png)






![image](https://user-images.githubusercontent.com/128334064/232948823-4e19d628-9656-4705-add3-2f363c26b363.png)



## Jenkins pipeline email notification:

How to integrate email notifications?
 
* Default Email Notifier

* Email Extension Plugin

### Default Email Notifier:

Follow the below steps to configure SMTP in your Jenkins instance.

Go to manage Jenkins > configure systems

![image](https://user-images.githubusercontent.com/128334064/231347358-692d4e31-10b1-4497-96b1-743165ba3c8c.png)

Scroll down and search for 'E-mail Notification'

![image](https://user-images.githubusercontent.com/128334064/231131580-4da82653-45fa-4ab3-8276-214b24404fd3.png)

SMTP host and port should be:

host:smtp.gmail.com

port: 465

Provide username and password in authentication block and check the Use SSL button.

After all the above steps click the option test configuration by sending test-email and now you will get the email which you mentioned.

### Email Extension Plugin

plugin called the [Mailer plugin](https://plugins.jenkins.io/mailer/), which will help you to send emails via Jenkins.

![image](https://user-images.githubusercontent.com/128334064/231341679-b52edc13-fd58-4b69-8aba-42d8f7880bcc.png)

You can install this plugin from the Jenkins plugging session. Before using this plugin make sure SMTP is configured in your Jenkins instance.

Goto manages Jenkins > configure systems > lookout for Extended E-mail Notification. Click on advance options and fill in the details as per the below screenshot.

![image](https://user-images.githubusercontent.com/128334064/231347069-53631373-ec80-4fb0-9f51-43eb6296cba6.png)

Now goto Jenkins and create a new pipeline and paste the below code:

pipeline {

    agent any

    stages {

        stage('Clone') {

            steps {

                echo "clone"

                    }

            }

            stage('Build') {

            steps {

                echo "build"

                    }

            }

            stage('Test') {

            steps {

                echo "test"

                    }

            }

            stage('Deploy') {

            steps {

                echo "deploy"

                    }

            }

        }

    post{

        always{

            emailext to: "catchmetejubhat@gmail.com",

            subject: "Test Email",

            body: "Test",

            attachLog: true

        }

    }

}

![image](https://user-images.githubusercontent.com/128334064/231352019-b2e6bd05-fa93-4767-9196-e3a3ab25c0ea.png)

Email that is being sent is 

![image](https://user-images.githubusercontent.com/128334064/231353247-18e655ce-2472-4564-accd-629e69b25a6c.png)









## Commit based Triggers
In Jenkins, a commit based trigger is a type of build trigger that allows Jenkins to automatically start build whenever changes are made to a version control repository.

follow the below steps to configure your Jenkins
 
**Step 1:** install **GitHub Integration Plugin**

![image](https://user-images.githubusercontent.com/124283814/231136784-f866a68a-ce64-480f-8edc-a4ef89b338ed.png)

**Step 2:** create repository in GitHub and add files in it.

![image](https://user-images.githubusercontent.com/124283814/231136878-d070aea7-d5c5-4156-b153-ca386299da18.png)

**Step 3:** create job and configure like below image.

![image](https://user-images.githubusercontent.com/124283814/231137002-2928bcbd-383a-4885-9ce7-488ee99b3c71.png)


**Step 4:** change some code in the file and do commit changes.

![image](https://user-images.githubusercontent.com/124283814/231137096-a10d0189-ef0a-4ed8-809b-56c54dadec9a.png)


**Step 5:** job will be build automatically once you  do commit.

![image](https://user-images.githubusercontent.com/124283814/231137269-69186397-f285-4211-aea1-aae2da300a76.png)

![image](https://user-images.githubusercontent.com/124283814/231137300-1cad9b66-e426-4509-9d78-0ba63f167e5d.png)



## Pull Request Based Triggers
In Jenkins, pull request based triggers are a type of build trigger that allows Jenkins to automatically start a build based on pull request events in GitHub. When a pull request is created, updated or merged in a specific branch, Jenkins can detect this event and trigger a build based on the defined set of rules. 

**Step 1:** install **GitHub Pull Request Builder Plugin**

![image](https://user-images.githubusercontent.com/124283814/231137601-94ac831b-2b08-4fd5-a32e-dc97ce868297.png)


**Step 2:** Go to Manage Jenkins > Configure System > search for GitHub Pull request Builder and do configuration like below image

![image](https://user-images.githubusercontent.com/124283814/231137666-e9acb9a6-c2f3-40b2-8712-815bd695e95f.png)


**Step 3:** create a job and in Configuration select GitHub Project and give project URL and in SCM select Git and do configuration like image below

![image](https://user-images.githubusercontent.com/124283814/231137711-bfdfebb6-0069-4406-b89b-ee67506e812c.png)

In build trigger section, select GitHub pull request builder and give user name and URL.

![image](https://user-images.githubusercontent.com/124283814/231137749-d987a6d0-8acf-497f-8e19-e458d9392028.png)


**Step 4:** create another branch and send pull request.

![image](https://user-images.githubusercontent.com/124283814/231137929-578c1949-b693-4fbf-a949-3d13c3e0486c.png)

**Step 5:** after creating pull request it will build automatically.

![image](https://user-images.githubusercontent.com/124283814/231138071-e9a73259-08e2-41f2-b5c7-8524451bf74c.png)


![image](https://user-images.githubusercontent.com/124283814/231138113-2f7bb79d-f236-4c10-8f6a-0b9b57bf1dea.png)


## Master-Slave Configuration 

In some cases, files may have different code and require multiple builds and the Jenkins server cannot handle multiple builds simultaneously for this, Master distributes the workload and allows us to run different builds on different environments each called a salve.

Your main Jenkins server is the Master. The Master’s job is to handle:
* Scheduling build jobs.
* Dispatching builds to the slaves for the actual execution.
* Monitor the slaves.
* Recording and presenting the build results.

A Slave is a Java executable that runs on a remote machine. Following are the characteristics of Jenkins Slaves:
* It hears requests from the Jenkins Master instance.
* Slaves can run on a variety of operating systems.
* The job of a Slave is to do as they are told to, which involves executing build jobs dispatched by the Master.
* You can configure a project to always run on a particular Slave machine, or a particular type of Slave machine, or simply let Jenkins pick the next available Slave.

Step 1: Setup new EC2 instance for slave.

Step 2. Create Jenkins user and Install Java, Maven in Slave node.

Step 3. upload public keys from master to slave node.

Step 4. verify SSH connection from master to slave

Step 5. Register slave node in Jenkins master.

Step 6. Run build jobs in Jenkins slave.


**Slave node configuration**
* Install java

      sudo apt-get update
      sudo apt-get install default-jdk –y

* Install Maven

      sudo apt-get install maven –y

* Create User as jenkins

      sudo useradd -m jenkins
      sudo -u jenkins mkdir /home/jenkins/.ssh

![image](https://user-images.githubusercontent.com/124283814/231360909-984a660a-dba7-4abd-9bda-d9cfc1cebdbe.png)

* Add SSH Keys from Master to Slave 

Execute the below command in Jenkins master EC2.

      sudo cat ~/.ssh/id_rsa.pub

Copy the output of the above command:

![image](https://user-images.githubusercontent.com/124283814/231361062-ac239dee-1bdf-4fef-9d34-68caf2f695c9.png)

* Now Login to Slave node and execute the below command

       sudo -u jenkins vi /home/jenkins/.ssh/authorized_keys

This will be empty file, now copy the public keys from master into above file.
Once you pasted the public keys in the above file in Slave, come out of the file by entering :wq!

* Now go into master node

      ssh jenkins@slave_node_ip

![image](https://user-images.githubusercontent.com/124283814/231361537-b3af7457-0f3d-4765-92f9-c63e3b810c8a.png)

this is to make sure master is able to connect slave node. once you are successfully logged into slave, type exit to come out of slave.

* Register slave node in Jenkins:

Now to go Jenkins Master > manage Jenkins > manage nodes.
![image](https://user-images.githubusercontent.com/124283814/231361826-f7e0dda4-63a5-4177-9264-0ae707ab2a67.png)

Click on new node > give name and check permanent agent > 
give name and no of executors as 1 > enter /home/jenkins as remote directory > 
select launch method as Launch slaves nodes via SSH >
enter Slave node ip address as Host.


![image](https://user-images.githubusercontent.com/124283814/231362378-81790472-e7f6-47ab-9d09-afb8700c1379.png)

      sudo cat ~/.ssh/id_rsa

Make sure you copy the whole key 

click Save > select Host key verification strategy as "manually trusted key verification strategy" > Click Save > Click on launch agent.
make sure it connects to agent node > Now you can kick start building the jobs, you will see Jenkins master runs jobs in slave nodes.

![image](https://user-images.githubusercontent.com/124283814/231643560-79eec72f-deac-439f-b220-f95783bf82e5.png)






      
       

