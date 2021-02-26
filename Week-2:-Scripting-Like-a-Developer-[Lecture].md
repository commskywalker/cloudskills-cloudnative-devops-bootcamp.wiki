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