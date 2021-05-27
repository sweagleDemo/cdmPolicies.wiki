Welcome to the cdmPolicies wiki!

Use the sidebar to navigate to the various policies.

## content

Every policy resides in its own folder in this repository and has 2 main files and a wiki page. 

file 1: the policy javascript (<policyName>.js). Contains the full javascript as it has been written and tested. check the wiki page to understand how it works. 

file 2: createPolicy.js which creates and publishes the policy in ServiceNow. The createPolicy.js must be executed as a background script in the sn_pace scope. It contains the policy script (in escaped format) so it can just be copy pasted, and run. Best is to open the createPolicy.js script in RAW in github and copy its content.  
