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

JENKINS_URL/job/JobName/build?token=TOKEN_NAME

JENKINS_URL: the IP and PORT which the Jenkins server is running
TOKEN_NAME: You have provided while selecting this build trigger.
//Example:
http://e330c73d.ngrok.io/job/test/build?token=12345








## Commit based Triggers
In Jenkins, a commit based trigger is a type of build trigger that allows Jenkins to automatically start build whenever changes are made to a version control repo.