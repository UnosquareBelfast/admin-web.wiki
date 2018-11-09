The Jenkins deployments use branches "jenkins/*". The are seen via multi branch in the mac-mini's running jenkins which is all setup with the permission for deploying to AWS.

Steps to deploy : 

- Merge the required branch into the appropriate jenkins/{BRANCH}. i.e master->jenkins/production
- Go to [mac-mini](http://mac-mini:8080) and login
- Click project "Admin Backend Multi Branch"
- Select the environment you want to deploy and click the **PLAY** icon
- From the drop down, select "Blue ocean' View and click on the running environment.
- When the build has complete without errors, you'll be asked if you'd like to do the deploy. [proceed/abort]
- Deploy done ..