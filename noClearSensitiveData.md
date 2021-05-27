## description

This policy will find all CDIs of which its name contains one of the keyWords that are provided. If a CDI keyName contains such a keyWord, the policy will check that its value is encrypted. If not encrypted, the policy will trigger a failure. 

![validation results](https://github.com/sweagleDemo/cdmPolicies/blob/main/noClearSensitiveData/img/validationResults.png)

The policy execution log will detail the loop progress and details. 

## mapping input

keyWords: a comma separated string 

There is a default value for keyWords: `pwd,password`

![mappedInput](https://github.com/sweagleDemo/cdmPolicies/blob/main/noClearSensitiveData/img/mappedInput.png)


## notes
in case the user enters an empty keyWord (example: password,,pwd,token), the policy will raise a warning but that on its own will not result in a compliancy failure. 
