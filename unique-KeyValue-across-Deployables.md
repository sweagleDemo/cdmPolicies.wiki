## description
This policy accepts a comma separated list of keyNames, and will check that the corresponding value is different across all mapped deployables. A failure is triggered in case the keyName is not found in the primary deployable. A warning is triggered in case the keyName is not found in one of the additional deployables. 

![screenshot](https://github.com/sweagleDemo/cdmPolicies/blob/main/uniqueKVcrossDeployables/img/validationResultPage.png)

## mapping input
1. keyName: comma separated list of keyNames
2. additionalDeployables: a list of additional deployables 

## notes:
* whitespaces on the provided keyNames are automatically trimmed
* in case no addtional deployables are provided, a failure is triggered and the policy execution is abandonned.
* keyNames are case sensitive
* in case a keyName is found multiple times in the primary deployable, a warning is raised as this is typically a sign of bad configuration data and makes troubleshooting more complicated.


