## Jenkins Build Triggers:

These are the most common Jenkins build triggers:

* Trigger builds remotely

* Build after other projects are built

* Build periodically

* GitHub hook trigger for GITScm polling

* Poll SCM

## Trigger Build Remotely

If you want to trigger your project built from anywhere anytime then you should select Trigger builds remotely option from the build triggers.

You’ll need to provide an authorization token in the form of a string so that only those who know it would be able to remotely trigger this project’s builds. This provides the predefined URL to invoke this trigger remotely.

predefined URL to trigger build remotely: 

![image](https://user-images.githubusercontent.com/128334064/231080341-a8562d63-e535-439b-a618-77c20f2f7269.png)









## Commit based Triggers
In Jenkins, a commit based trigger is a type of build trigger that allows Jenkins to automatically start build whenever changes are made to a version control repository.

Step 1: We need to install **GitHub integration plugin**
![ct1](https://user-images.githubusercontent.com/124283814/231080619-c8b0c02a-cc6c-4c2b-84df-5fabed56f61a.PNG)

Step 2: Create a repository in your GitHub account.
![ct2](https://user-images.githubusercontent.com/124283814/231116677-19686241-b00e-4cc5-974f-080f0f08497e.PNG)

Step 3: Create webhook using Jenkins URL.

Step 4: Create job in Jenkins and configure as below image:
![ct3](https://user-images.githubusercontent.com/124283814/231118137-37826daa-a7c6-47f3-b587-048461bee4ba.PNG)
 
Step 5: Make some changes to repository and do commit.
![ct4](https://user-images.githubusercontent.com/124283814/231119705-90e48e4c-9cb6-49d4-8e1d-17a97c53fcbc.PNG)

Step 6: build will start automatically once you do commit.
![ct](https://user-images.githubusercontent.com/124283814/231120523-069cef13-b516-4978-b0d7-df6b6b623243.PNG)
![ct5](https://user-images.githubusercontent.com/124283814/231120862-2d745837-2db0-4267-82a2-81bfd5b69f66.PNG)



## Pull Request Based Triggers
In Jenkins, pull request based triggers are a type of build trigger that allows Jenkins to automatically start a build based on pull request events in GitHub. When a pull request is created, updated or merged in a specific branch, Jenkins can detect this event and trigger a build based on the defined set of rules. 

Step 1:
![prt1](https://user-images.githubusercontent.com/124283814/231123289-78f5a684-5a88-40a6-838a-530b410ff3dc.PNG)

Step 2:
![prt6](https://user-images.githubusercontent.com/124283814/231124117-48161503-a524-4c6f-8116-46690dc72e94.PNG)

Step 3: 
![prt4](https://user-images.githubusercontent.com/124283814/231124414-8f83eb70-431c-4025-bc93-8622aef55c2b.PNG)
![prt5](https://user-images.githubusercontent.com/124283814/231124467-77d3a0d7-4fa6-496c-bd73-9d5f465ecc42.PNG)

Step 4:
![prt9](https://user-images.githubusercontent.com/124283814/231125528-35df0d50-c976-4978-81c3-bfbc4776732c.PNG)
![prt8](https://user-images.githubusercontent.com/124283814/231125625-69413de2-e549-488e-91ee-433d8678d6f3.PNG)

Step 5:
![prt7](https://user-images.githubusercontent.com/124283814/231125707-8922cfa9-ff1f-471d-9843-4a163d2274ea.PNG)

