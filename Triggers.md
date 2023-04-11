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










## Commit based Triggers
In Jenkins, a commit based trigger is a type of build trigger that allows Jenkins to automatically start build whenever changes are made to a version control repository.

Step 1: install **GitHub Integration Plugin**
![ct1](https://user-images.githubusercontent.com/124283814/231080619-c8b0c02a-cc6c-4c2b-84df-5fabed56f61a.PNG)

Step 2:
![ct2](https://user-images.githubusercontent.com/124283814/231126793-f1e00db2-a0ab-4504-9d72-61195568a061.PNG)

Step 3:
![ct3](https://user-images.githubusercontent.com/124283814/231126840-2eaa270c-67af-4c2c-9af1-7ec106102c11.PNG)

Step 4:
![ct4](https://user-images.githubusercontent.com/124283814/231126881-adce820e-2ab4-49d1-a9f4-bcc83bc6c8e8.PNG)

Step 5:
![ct5](https://user-images.githubusercontent.com/124283814/231126910-cfed47b5-ca4c-4c75-9f3f-35b376dbb2d6.PNG)
![ct](https://user-images.githubusercontent.com/124283814/231127847-71f50000-99ce-4a1e-8f16-f1bb07f42cdb.PNG)


