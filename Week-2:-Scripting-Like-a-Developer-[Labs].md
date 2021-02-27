## :muscle: Labs :muscle:

The practical component this week included working through the following six projects:

## Project 1: Setting up a dev environment

* Setting up Visual Studio Code onde Windows 10
* Install PS and Python Extensions
* Install VS Code "One Dark Pro" and "Hackpot" themes
* Request access/Create to GitHub Codespaces (same as VS Code, but online)

## Project 2: Reusable and clean Python code

Objective: Using Python and [Boto3 SDK](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) with functional programming (main function calling another function) to create an AWS S3 bucket

### 1. Pre-requisites:

* Clone this repo locally, create folders Week2 > Python, create s3.bucket.py
* Install pylint linter extension (suggested by VS Code)
* Had to reinstall Python to correct problem with PATH (Windows 10 environment variables) 
* Upgraded pip version (found permission error)
* Install boto3 library - run in VS Code `pip install boto3`

### 2. Python Code (post linting):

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

### 3. Explaining The Code

**3.1 Imported required libraries:**
  * sys - to receive arguments at runtime
  * logging - to improve exception traceability
  * boto3 - to call upon AWS resources
```python3
import sys
import logging
import boto3
```

**3.2 Main function:**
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

**3.3 Create_s3bucket function:**

3.3.1 Define the create_s3bucket function, passing the argument `(b_name)` -> `def create_s3bucket(b_name)`

**OBS3: The variable `b_name` is used as argument, instead of `bucket_name`, because this one has a local context. Otherwise it would shadow the global variable, resulting in linting warnings**

3.3.2 Connecting via low-level client 

* The way chosen by Mike Levan for Boto3 to interact with AWS was using [low-level clients](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/clients.html). They provide low-level interfaces, with methods mapping almost 1:1 with AWS service APIs. An alternative would be to use higher-level interfaces known as [Resources](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/resources.html) 

**OBS4: Boto3 will look for AWS CLI's previously set up configuration parameters (a.k.a. `aws configure`) to use here**

* Initializing the client: 
  * Define a variable (`s3_client`) to call the boto3 client interface -> `s3_client=boto3.client`
  * Inform to which AWS Service this client corresponds to (in this case S3) -> `boto3.client('s3',)`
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

If succeeded, it should print the information regarding the bucket created. However, it is important to notice that, in this case, we didn't provide exception handling - therefore it's not clear what would happen should the creation fail. [This page](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/error-handling.html?highlight=exception) ilustrates how to implement that error handling at low-level client.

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

**3.4 Receive `bucket_name` from user input via runtime -> `bucket_name = sys.argv[1]`**

**3.5 Ensure the code is running as the main application, not as an imported file:**  
```python3
if __name__ == '__main__':
    main()
``` 

## Project 3: Reusable and clean PowerShell code

Objective: Using [PowerShell (PS)](https://docs.microsoft.com/pt-br/powershell/scripting/overview?view=powershell-7.1) with OOP to create a new Resource Group in Azure

### 1. PowerShell Code (post linting):

```pwsh
function New-ResourceGroup {
    [cmdletbinding(SupportsShouldProcess)]
    param (
        [parameter(Mandatory)]
        [string]$rgName,

        [parameter(Mandatory)]
        [string]$location
    )
    $params = @{
        'Name' = $rgName
        'Location' = $location
    }
    if ($pscmdlet.ShouldProcess('location')){
        New-AzResourceGroup @params
    }
}
```

### 2. Explaining The Code: 

**2.1 New-ResourceGroup function:**

* Define the function -> `function New-ResourceGroup`

[A function in PowerShell](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions?view=powershell-7.1) is a list of statements that can accepts parameters, and can be as complex as a cmdlet or an application program. [Cmdlets](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview?view=powershell-7.1), are lightweight commands, small scripts, based on .NET classes, intended to perform a single specific function

**OBS1: PowerShell has a [naming convention for its functions](https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/09-functions?view=powershell-7.1) that dictates the `ApprovedVerb-SingleNoun` syntax**

**2.2 Cmdletbinding:**

* Use the `cmdletbinding` attribute to turn this into an advanced function -> `[cmdletbinding(SupportsShouldProcess)]`

[Cmdletbinding](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_cmdletbindingattribute?view=powershell-7.1) is a PS function attribute that allows the function to operate as a cmdlet compiled in C#. 

**OBS2: For Mike's example, apparently, there was no reason that could justify turning it to advanced function. However, adding the [SupportsShouldProcess](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_cmdletbindingattribute?view=powershell-7.1#supportsshouldprocess) argument provides a purpose, because it adds, for example, the Confirm parameter, which prompts the user before it runs the command on each object in the PS pipeline**

**2.3 Defining the parameters:**
 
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
