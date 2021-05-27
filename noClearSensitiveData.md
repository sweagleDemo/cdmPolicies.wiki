## description

this policy will find all CDIs of which its name contains one of the keyWords that are provided. If a CDI contains such a keyWord, the policy will check that its value is encrypted. If not encrypted, the policy will trigger a failure. 

![validation results](https://github.com/sweagleDemo/cdmPolicies/blob/main/noClearSensitiveData/img/validationResults.png)

the policy execution log will detail the loop progress and details. 

## mapping input

keyWords: a comma separated string 

![mappedInput](https://github.com/sweagleDemo/cdmPolicies/blob/main/noClearSensitiveData/img/mappedInput.png)


## notes
in case the user enters an empty keyWord (example: password,,pwd,token), the policy will raise a warning but that on its own will not result in a compliancy failure. 
