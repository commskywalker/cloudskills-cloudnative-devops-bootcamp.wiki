Date: February 17th 2021

## :blue_book: Lecture - Developer Theory :blue_book:

Objective: Core developer theory for DevOps and how to code like a developer

### 1. Managing IaC (Infrastructure as Code) - Immutable x Mutable

Immutable | Mutable
------------ | -------------
Based on a state, which if basically metadata about an environment/workload | Code works independently
If you change a resource, it will check consistency against the state. If not consistent, the IaC management tool will discard the changes, reverting back to the defined state | Run the code as much as you want and it will not impose restrictions - it will provision/deprovision the resources as per that particular execution
Example: Terraform | Example: Ansible

Good video from Hashicorp explaning [Mutable x Immutable](https://www.hashicorp.com/resources/what-is-mutable-vs-immutable-infrastructure)

### 2. Declarative x Imperative

Declarative | Imperative
------------ | -------------
Describe the outcome | Explicit the instructions
Tell me what to do, not how to do it | Tell me how to do it
Examples: Terrraform, Cloudformation, Go | Examples: Java, C#, C++

**OBS: Python is considered both declarative and imperative**

### 3. Procedural x Object Oriented Programming (OOP) x Functional

* **OOP:** A programming paradigm based on the concept of objects, which may contain data, in the form of fields, often known as attributes; and code, in the form of procedures, often known as methods. A blueprint, with reusable simple pieces of code.   

* **Functional:** A programming paradigm that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data. Like a mathematical function. A solution for a problem that is easily expressed in terms of functions. Examples: Mathematical operations, AI, pattern matching.

* **Procedural:** A programming paradigm, derived from structured programming, based upon the concept of the procedure call. Procedures, also known as routines, subroutines, or functions, simply contain a series of computational steps to be carried out.

Declarative | Imperative
------------ | -------------
Functional and OOP | Procedural and OOP

### 4. Idempotence

* Property of certain operations in mathematics and computer science whereby they can be applied multiple times without changing the result beyond the initial application: 
  * Making the same call again doesn't change the result 
  * Making multiple identical requests has the same effect of a single request

### 5. Testing Code

**Unit Tests**
Tests that verify the functionality of a specific section of code, usually at the function level. In an object-oriented environment, this is usually at the class level, and the minimal unit tests include the constructors and destructors.

For Python we use [unittest](https://docs.python.org/3/library/unittest.html) library and for PowerShell we use the Pester[](https://pester.dev/) framework.

**Mock Tests**
An approach to unit test that allows you to make assertions (confirmations). It allows you to replace parts of your system under test with mock objects and make assertions about how they have been used.

In Python, we use the [unittest.mock](https://docs.python.org/3/library/unittest.mock.html) library.

**Regression Tests**
Focuses on finding defects after a major code change has occurred. Specifically, it seeks to uncover software regressions, as degraded or lost features, including old bugs that have come back. Such regressions occur whenever software functionality that was previously working correctly, stops working as intended. Typically, regressions occur as an unintended consequence of program changes, when the newly developed part of the software collides with the previously existing code.

**Linting**
Checks the code for syntax errors

**TDD - Test Driven Development**
Writing tests prior to code itself

### 6. Q&A

Terratest - Framework to unit/mock test your Terraform code using Go

Terraform (IaC - Provisioning) x Ansible (Configuration Management) 

PSScriptAnalyzer - Linter for PowerShell (PS)

Pester - Testing Terraform with PS

One repo (application) per module

Avoid learning two languages in parallel 

## :computer: Preparing Your Dev Environment :computer:

### 1. Billing Management

Setting up billing budgets for AWS and Azure account

AWS | Azure
------------ | -------------
Billing > Budgets > Create a new budget > Cost budget | Cost Management + Billing > Cost Management > Budgets > Add
Monthly, USD 20, 50%, 75%, 90% | Billing Month, USD 20, 50%, 75%, 90%
No surprises here :) | **OBS: Alert e-mail didn't work using @gmail.com, only the Microsoft account used to register on Azure.**

### 2. Setting up Azure and AWS CLIs

**Azure:** https://docs.microsoft.com/pt-br/cli/azure/install-azure-cli

After installing, open Powershell and type `az login` and enter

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

## :muscle: Labs :muscle:

The practical component this week included working through the following six projects:

### Project 1: Setting up a dev environment

* Setting up Visual Studio Code onde Windows 10
* Install PS and Python Extensions
* Install VS Code "One Dark Pro" and "Hackpot" themes
* Request access/Create to GitHub Codespaces (same as VS Code, but online)

### Project 2: Reusable and clean Python code

Objective: Using Python and [Boto3 SDK](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) with functional programming (main function calling another function) to create an AWS S3 bucket

**1. Pre-requisites:**

* Clone this repo locally, create folders Week2 > Python, create s3.bucket.py
* Install pylint linter extension (suggested by VS Code)
* Had to reinstall Python to correct problem with PATH (Windows 10 environment variables) 
* Upgraded pip version (found permission error)
* Install boto3 library - run in VS Code `pip install boto3`

**2. Python Code (post linting):**

```python3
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
    s3_client=boto3.client(
        's3',
    )

    s3_bucket = s3_client.create_bucket(
        Bucket=b_name,
        ACL='private',
    )

    print(s3_bucket)

bucket_name = sys.argv[1]

if __name__ == '__main__':
    main()

```

**3. Explaining The Code:** 

3.1 Imported required libraries:
  * sys - to receive arguments at runtime
  * logging - to improve exception traceability
  * boto3 - to call upon AWS resources
```python3
import sys
import logging
import boto3
```

3.2 Main function:
* Define the main function -> `def main():`
* Call the create_s3bucket function, passing the `bucket_name` variable as argument -> `create_s3bucket(bucket_name)`

**OBS1: This variable will receive the bucket name value, later on, via user input in the main function call**

* Enclosure the main function call with try/except block:
```python3
try:
    def main():
        """Main function"""
        create_s3bucket(bucket_name)

except SyntaxError as synterr:
    logging.exception(synterr)
```
**OBS2: Even though I used the SyntaxError exception, other [Python exceptions](https://docs.python.org/3/library/exceptions.html) could be used as well. In the example, the instructor used the generic `Exception`, but it resulted in linting warnings for using too much generic exception**

3.3 Create_s3bucket function:

3.3.1 Define the create_s3bucket function, passing the argument `(b_name)` -> `def create_s3bucket(b_name)`

**OBS3: The variable `b_name` is used as argument, instead of `bucket_name`, because this one has a local context. Otherwise it would shadow the global variable, resulting in linting warnings**

3.3.2 Connecting via low-level client 

* The way chosen by Mike Levan for Boto3 to interact with AWS was using [low-level clients](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/clients.html). They provide low-level interfaces, with methods mapping almost 1:1 with AWS service APIs. An alternative would be to use higher-level interfaces known as [Resources](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/resources.html) 

**OBS4: Boto3 will look for AWS CLI's previously set up configuration parameters (a.k.a. `aws configure`) to use here**

* Initializing the client: 
  * Define a variable (`s3_client`) to call the boto3 client interface -> `s3_client=boto3.client`
  * Inform to which AWS Service this client corresponds to (in this case S3) -> `boto3.client('s3',)``
```python3
s3_client=boto3.client(
        's3',
    )
```

3.3.3 Calling the `create_bucket` method:

* Define a variable (`s3_bucket`) to receive the call from boto3 `create_bucket` method from the previous variable -> `s3_bucket = s3_client.create_bucket`

* As described in the [SDK documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html#S3.Client.create_bucket), this method call accepts key-values to be passed as arguments:
  * [REQUIRED] Bucket='string', for the bucket name 

**OBS5: In this case, it will receive the string value from the variable `bucket_name` -> `Bucket=bucket_name`**

  * ACL='string', for the access level (e.g.: private, public)

**OBS6: This is an optional parameter that Mike chose to pre-define the value -> `ACL='private'`**

3.3.4 Print the method call response:

* Print the `s3_bucket` variable to display the create call response -> `print(s3_bucket)`

**OBS7: If succeeded, it should print the information regarding the bucket created. However, it is important to notice that, in this case, we didn't provide exception handling - therefore it's not clear what would happen should the creation fail. [This page](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/error-handling.html?highlight=exception) ilustrates how to implement that error handling at low-level client.**

With the previous steps completed, the create_s3bucket should look like this:
```python3
def create_s3bucket(b_name):
    """Initializes boto3 client, creates an s3 bucket and prints bucket info"""
    s3_client=boto3.client(
        's3',
    )

    s3_bucket = s3_client.create_bucket(
        Bucket=b_name,
        ACL='private',
    )

    print(s3_bucket)

```

3.4 Receive `bucket_name` from user input via runtime -> `bucket_name = sys.argv[1]`

3.5 Ensure the code is running as the main application, not as an imported file:  
```python3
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
