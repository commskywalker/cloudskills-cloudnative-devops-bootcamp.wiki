Date: February 17th 2021

## Lecture

Objective: Core developer theory for DEvOps and how to code like a developer

### Billing Management

Setting up billing budgets for AWS and Azure account

**AWS:** Billing > Budgets > Create a new budget > Cost budget

Monthly, USD 20, 50%, 75%, 90%

**Azure:** Cost Management + Billing > Cost Management > Budgets > Add

Billing Month, USD 20, 50%, 75%, 90%

**OBS: Alert e-mail didn't work using @gmail.com, only the Microsoft account used to register on Azure.**

### Setting up Azure and AWS CLIs

**Azure:** https://docs.microsoft.com/pt-br/cli/azure/install-azure-cli

After installing, open Powershell and type "az login" and enter

**OBS: If you need to login using a different browser/window/Microsoft account:**
* Cancel the command (CTRL+C) and press "s"
* Run the command `az login --use-device-code`
* Choose the browser/window and open https://microsoft.com/devicelogin
* Inform the code received in the PowerShell CLI    
* Choose the appropriate Microsoft account 

**AWS:** https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

After installing, open AWS Management Console on web browser:
* Navigate to IAM > Create user > Programmatic user
* Create user Group (Administrators)
* Attach the AdministratorAccess policy to the group
 
After that, open PowerShell and type `aws configure` and enter

**Document somewhere safe** (e.g.: password vault) and inform:
* User Access Key ID
* User Secret Access Key ID
* Default region name (used us-east-1)
* Default output format (used none)

## Developer Theory 

### Immutable x Mutable

Immutable: Manage IaC (Infrastructure as a Code) based on a state, which if basically metadata about an environment/workload.

If you change a resource, it will check consistency against the state, and if not consistent, the IaC management tool will discard the changes, reverting back to the defined state.

Example: Terraform

Mutable: Manage IaC (Infrastructure as a Code) using code that works independently - that is, you can run the code as much as you want and it will not impose restrictions - it will provision/deprovision the resources as per that particular execution 

Example: Ansible

### Declarative x Imperative

**Declarative:** Describe the outcome. Tell me what to do, not how to do it. 

Examples: Terrraform, Cloudformation, Go

**Imperative:** Explicit the instructions. Tell me how to do it.

Examples: Java, C#, C++

**OBS: Python is considered both declarative and imperative**

### Procedural x Object Oriented Programming (OOP) x Functional

* **OOP:** Defining classes, objects and methods. Reusable, simple pieces of code. A blueprint.

* **Functional:** Like a mathematical function. A solution for a problem that is easily expressed in terms of functions. Mathematical operations, AI, pattern matching.

* **Procedural:** A set of steps. When you want to divide a process into procedures.

Imperative: Procedural and OOP

Declarative: Functional and OOP

### Idempotence

* Make the same call without the result changing
* Making multiple identical requests has the same effect of a single request

### Testing: Regression, Unit and Mock

* Unit - Tests a specific component or functionality
* Mock - An approach to unit testing  (e.g.: An assertion, a confirmation)
* Regression - Confirms if recent change affects existing features
* Linting - Checking the code for syntax errors

TDD - Test Driven Development - Writing tests prior to code itself

### Q&A

Terratest - Framework to unit/mock test your Terraform code using Go

Terraform (IaC - Provisioning) x Ansible (Configuration Management) 

PSScriptAnalyzer - Linter for PowerShell (PS)

Pester - Testing Terraform with PS

One repo (application) per module

Do not learn two languages in parallel 

## Labs

The practical component this week included working through the following six projects:

### Project 1: Setting up a dev environment

* Setting up Visual Studio Code onde Windows 10
* Install PS and Python Extensions
* Install VS Code "One Dark Pro" and "Hackpot" themes
* Request access/Create to GitHub Codespaces (same as VS Code, but online)

### Project 2: Reusable and clean Python code

Pre-requisites:

* Clone this repo locally, create folders Week2 > Python, create s3.bucket.py
* Install pylint linter extension (suggested by VS Code)
* Had to reinstall Python to correct problem with PATH (Windows 10 environment variables) 
* Upgraded pip version (found permission error)
* Install boto3 library - run in VS Code `pip install boto3`

Coding to create a new AWS S3 bucket: 

* Used functional programming (main function calling create_s3bucket function)
* Import boto3 (to call upon AWS resources) and sys (to receive arguments at runtime)
* Define the main function -> `def main():`
* Call the create_s3buket function, passing the bucket_name variable as argument -> `create_s3buket(bucket_name)`
  * This variable will receive the bucket name value, later on, via user input in the main function call
* Define the create_s3bucket function, passing the argument (bucket_name) as above. Then:
  * Connect to the client. The client is, from authentication perspective, what is used to connect to AWS
  * **OBS: boto3 will look for AWS CLI's previously set up configuration parameters to use here**
  * **Setting up the client:** 
    * Define a variable "s3_bucket" to call the boto3 library client "boto3.client" -> `s3_bucket=boto3.client`
    * Pass the resource used by client - in this case s3 -> `boto3.client('s3',)`
  * **Use boto3's create_bucket function:**
    * Define another variable "bucket" to call the boto3 "create_bucket" function from the previous variable -> `bucket = s3_bucket.create_bucket`
    * boto3's function call requires key-values to be passed as arguments:
      * Bucket, for the bucket name 
        * In this case, it will receive from the variable "bucket_name" -> `Bucket=bucket_name`        
      * ACL, for the access level (e.g.: private, public)
        * In this case, Mike decided to pre-define the value as private -> `ACL='private'` (but it could be received from main as well)
  * Print the bucket variable to display the information regarding the bucket that has been created -> print(bucket)
  * **Outside of the create_s3bucket function definition block**, make the bucket_name variable receive the value via runtime -> `bucketname = sys.argv[1]`
* Afterwards:
  * Put the main definition and function call in a try/except block, to catch and display errors:
  ``` 
    try:
      def main():
      (...)
    except
  ```
  * Ensure the code is running as the main application, not as imported file:  
  ```
    if __name__ == '__main__':
      main() 
  ``` 

After all ready, it should look like this:
```
"""This script creates a private AWS S3 bucket using Boto3 client.
   It expects user input for bucket name (must be globally unique)
   Note: In order to properly execute, the AWS CLI must be configured -> aws configure"""

import sys
import logging
import boto3

try:
    def main():
        """Main function"""
        create_s3bucket(bucket_name)

except SyntaxError as synterr:
    logging.exception(synterr)

def create_s3bucket(b_name):
    """Initializes boto3 client, creates an s3 bucket and prints bucket info"""
    s3_bucket=boto3.client(
        's3',
    )

    bucket = s3_bucket.create_bucket(
        Bucket=b_name,
        ACL='private',
    )

    print(bucket)

bucket_name = sys.argv[1]

if __name__ == '__main__':
    main()

```


### Project 3: Reusable and clean PowerShell code

Coding to create a new Resource Group in Azure: 

* Define the function -> `function New-ResourceGroup`
* PowerShell (PS) has a [naming convention for its functions](https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/09-functions?view=powershell-7.1) that dictates the `ApprovedVerb-SingleNoun` syntax
* "Use a cmdletbinding to make it an advanced function"
* [Cmdletbinding](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_cmdletbindingattribute?view=powershell-7.1) is a PS attribute that allows the function to operate as cmdlets compiled in C#
* [Cmdlets](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview?view=powershell-7.1), in turn, are lightweight commands, small scripts, based on .NET classes, intended to perform a single specific function  
* Use the ["param" statement](https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/09-functions?view=powershell-7.1#parameters) to define two mandatory parameters, separated by comma:
  * rgName - Resource Group Name ->
   ```
     [parameter(Mandatory)]
     [string]$rgName,
   ```
  * location - region where it will be located -> 
   ```
      [parameter(Mandatory)]
      [string]$location,
   ```
  * **OBS: The parameters are read and stored in variables - in  PS variables begin with $**
* Define a PS [splatting variable](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_splatting?view=powershell-7.1) named "params" -> 
   ```
     $params = @{
       'Name' = $rgName
       'Location' = $location
     }
   ```
   
* This variable is equivalent to a table/collection of values - in this case, all stored in individual variables  
* When referred, those values will be passed to the command as a single unit. The purpose is to simplify the the cmdlet call
* Call the standard PS cmdlet "New-AzResourceGroup" passing the "params" variable -> `New-AzResourceGroup @params`
* **OBS: Bumped into the error "Your Azure credentials have not been set up or have expired, please run Connect-AzAccount to set up your Azure credentials."**
* **OBS (ctnd): Running `az login --use-device-code` didn't work, so I tried `Connect-AzAccount`, which apparently did the same, but somehow worked to maintain my PS terminal in VS Code logged in so it could run the cmdlet** 

### Project 4: Linting in PowerShell and Python

Python - pylint

* Install pylint -> `pip install pylint` (had to reinstall mine)
* OBS on pylint/Python and PATH
* Run `pylint .\s3bucket.py`
* Added docstrings for module (script) and classes (main and create_s3bucket) 
* Improved exception handling using stack tracing:
  * Added `import logging`
  * Changed from `except Exception` to `except SyntaxError`
  * Changed from `print` to `logging.exception`
* Changed from `e` to `synterr` to conform to snake_case naming style

PowerShell - PSScryptAnalyzer

* Create a new file linting.ps1 in the same directory as the file to be analyzed
* Run in VS code PS terminal `Invoke-ScriptAnalyzer -Path .`
* Added `SupportsShouldProcess` as a parameter to cmdletbinding
* Added an if statement to check for the location, using the ShouldProcess ->
 ```if ($pscmdlet.ShouldProcess('location')){```
* Moved the New-AzResourceGroup @params to inside the if block

### Project 5: Testing in PowerShell and Python

Unit Testing

PowerShell - Pester

* Describe to which PS function you're testing against -> 
  ```
     Describe "New-ResourceGroup" {
       $location = 'eastus2'
       $name = 'cloudskillsbootcamp'
  ```
* "It" is metadata for human readability regarding the test
* $name | Should be 'cloudskillsbootcamp' checks if the variable name has a value of 'cloudskillsbootcamp' 

Python - unittest

* Import unittest library
* Define a class of type TestCase -> `class TestS3(unittest.TestCase):`
* Test for exact value for bucket name ->
  ```
    def test_bucket_name_value(self):
      bucket = 'saulolf-cloudskills87'
      self.assertEqual(bucket, 'saulolf-cloudskills87')
  ``` 
* Do the same for region
* Test for correct data type for bucket name - in this, expected string ->
  ```
    def test_bucket_name_is_string(self):
      bucket = 'saulolf-cloudskills87'
      self.assertTrue(type(bucket, str))
  ```
* Do the same for region
* Check if the test itself is running as main, instead of being imported ->
  ```
    if __name__ == '__main__':
     unittest.main()
  ```
### Project 6: Documenting code

Document the readme.md file, adding sections
* Title
* WIP
* PowerShell Code
* How to Use The PowerShell Code
* Python Code
* How to Use The Python Code
* Examples
* Testing
* Contributors
