## Jenkins Build Triggers:

These are the most common Jenkins build triggers:

* Trigger builds remotely

* Build after other projects are built

* Build periodically

* Poll SCM

* GitHub hook trigger for GITScm polling

### 1)Trigger Build Remotely

If you want to trigger your project built from anywhere anytime then you should select Trigger builds remotely option from the build triggers.

You’ll need to provide an authorization token in the form of a string so that only those who know it would be able to remotely trigger this project’s builds. 

predefined URL to trigger build remotely: 

![image](https://user-images.githubusercontent.com/128334064/231080341-a8562d63-e535-439b-a618-77c20f2f7269.png)

Examples:

### 2)Build after other projects are built:

A new build will be triggered for this project just after other builds are finished.

There are three options under this,

1. Trigger only if the build is stable : A build is stable if it was built successfully and no publisher reports it as unstable

2. Trigger even if the build is unstable: A build is unstable if it was built successfully and one or more publishers report it unstable

3. Trigger even if the build fails

### 3)Build periodically:

In the build periodically option, we need to give a proper format of time during which we need to build our job.

This field follows the syntax of cron , each line consists of 5 fields separated by TAB or whitespace:

![image](https://user-images.githubusercontent.com/128334064/231117282-ccd1e2a9-ed1f-4a7f-b168-93d9e94bac29.png)

Minutes within the hour (0–59)

HOUR	The hour of the day (0–23)

DOM	The day of the month (1–31)

MONTH	The month (1–12)

DOW	The day of the week (0–7) where 0 and 7 are Sunday.


### 4)Poll SCM:

Poll SCM option is almost similar to the build periodically option. Here also, we can give the timer but the difference is that build will only 

be executed when any code changes will be detected during that time duration.

### 5)GitHub hook trigger for GITScm polling


## Jenkins pipeline email notification:

How to integrate email notifications?
 
* Default Email Notifier

* Email Extension Plugin

1)Default Email Notifier:

Follow the below steps to configure SMTP in your Jenkins instance.

Go to manage Jenkins > configure systems

![image](https://user-images.githubusercontent.com/128334064/231131333-ae3645fc-0c00-4f61-bd5c-0992ce6cd373.png)

Scroll down and search for 'E-mail Notification'

![image](https://user-images.githubusercontent.com/128334064/231131580-4da82653-45fa-4ab3-8276-214b24404fd3.png)

SMTP host and port should be:

host:smtp.gmail.com

port: 465

Provide username and password in authentication block and check the Use SSL button.

After all the above steps click the option test configuration by sending test-email and now you will get the email which you mentioned.

2)Email Extension Plugin

plugin called the [Mailer plugin](https://plugins.jenkins.io/mailer/), which will help you to send emails via Jenkins.





## Commit based Triggers
In Jenkins, a commit based trigger is a type of build trigger that allows Jenkins to automatically start build whenever changes are made to a version control repository.

Step 1: install **GitHub Integration Plugin**
![image](https://user-images.githubusercontent.com/124283814/231129040-01f0b684-b873-464a-8ef0-e80ea87334dd.png)

Step 2:
![image](https://user-images.githubusercontent.com/124283814/231128355-a66c54ee-dc70-4fcb-a533-a1d2e0552642.png)

Step 3:
![image](https://user-images.githubusercontent.com/124283814/231129408-1a5791cc-6135-4c35-81ec-3df8983dfd2a.png)

Step 4:
![image](https://user-images.githubusercontent.com/124283814/231130191-6fa7b2ac-f325-4397-89e7-cf1acad81bf3.png)


Step 5:
![image](https://user-images.githubusercontent.com/124283814/231130477-9c68b5e8-8326-4a7f-bcb7-309322c1c16c.png)

![image](https://user-images.githubusercontent.com/124283814/231128800-29e4fe3e-382a-48d9-8bc1-c9b94390b644.png)

## Pull Request Based Triggers
In Jenkins, pull request based triggers are a type of build trigger that allows Jenkins to automatically start a build based on pull request events in GitHub. When a pull request is created, updated or merged in a specific branch, Jenkins can detect this event and trigger a build based on the defined set of rules. 

Step 1: install Plugin
![image](https://user-images.githubusercontent.com/124283814/231131459-f6665429-7ec9-4e16-ad80-1a516d49940b.png)

Step 2: Configure System
![image](https://user-images.githubusercontent.com/124283814/231131730-5be10789-324a-49b9-8733-7bfeb16dedfe.png)

Step 3: create a job and Configure it 
![image](https://user-images.githubusercontent.com/124283814/231131998-37d5ad0a-9ea0-4e57-bf58-8e36364aabe9.png)
![image](https://user-images.githubusercontent.com/124283814/231132297-7d3c6d67-b67b-46d8-8123-d2e3b6843d1d.png)



