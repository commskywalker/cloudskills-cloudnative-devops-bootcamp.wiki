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
* Run the command "az login --use-device-code"
* Choose the browser/window and open https://microsoft.com/devicelogin
* Inform the code received in the PowerShell CLI    
* Choose the appropriate Microsoft account 

**AWS:** https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

After installing, open AWS Management Console on web browser:
* Navigate to IAM > Create user > Programmatic user
* Create user Group (Administrators)
* Attach the AdministratorAccess policy to the group
 
After that, open PowerShell and type "aws configure" and enter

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
* Install VS Code "One Dark Pro" and Hackpot theme
* Request access/Create to GitHub Codespaces (same as VS Code, but online)

### Project 2: Reusable and clean Python code

### Project 3: Reusable and clean PowerShell code

### Project 4: Linting in PowerShell and Python

### Project 5: Testing in PowerShell and Python

Project 6: Documenting code