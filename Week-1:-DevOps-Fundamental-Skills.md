Date: February 10th 2021

## Lecture

The lecture for week one of the bootcamp covered fundamental DevOps skills and behaviours.

Some of the key talking points discussed by Michael Levan covered the following topics.

### Required security skills:

* Static code analysis - Linters etc
* Unit test - Confirms code is doing what it is supposed to be doing
* Performance test - Speed of application

### Command-Line (CLI):

* Should be a cmd line wizard
* Azure CLI
* AWS CLI
* CLI tool is just a middleman to an API

### Version/Source Control:

* Place to store code
* Version control == mange versions
* Collaboration
* Less bugs
* Everyone is aware
* NB: Always have Prod level code reviewed!

Distributed Version control:
* GitHub

### CI/CD:

* Build, test, and create an artifact out of the code to be used in deployment
* Deploy the code simply
* Continuous Delivery: Allows you to automatically deploy code daily, weekly, hourly, etc.
* Continuous Deployment: Auto-Deploy each time you commit code

### References:

 - [ ] The Phoenix Project
 - [ ] The DevOps Handbook
 - [ ] Accelerate

Mike Pfeiffer presented some extremely important non-technical points that are essential in succeeding in a high performing team:

* Leadership and communication are going to be the bridge to success.
* Have a clear vision and principles to live by.
* Need to be able to effectively convey a message in a meeting/interview.
* Successful people don't do stuff that doesn't work - so **Let. It. GO!**
* The right culture of the company is key. Audit the culture of the company:
  * What **problem** are they trying to solve?
  * What is their **vision**?
  * What is their **mission**, is it documented?
  * Do they document their **principles**?
  * Research the company I want to work at.

### CloudSkills Guiding Principles and Winning Patterns:

![Cloudskills Guiding Principles](https://user-images.githubusercontent.com/57694018/108438322-cd656080-722d-11eb-9c5c-d74f522ea7a4.png)

**OBS: In order to referr this image here, I had to:**
* Create an issue
* In the issue comment, upload the image
* Insert the image by pasting the URL in the field

## Labs

The practical component this week included working through the following five projects:

### Project 1: [Getting started with GitHub](https://github.com/join?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home)

The objective is to create a new GitHub account and a first repository (repo).

Pre-requisites: Valid e-mail account.

### Project 2: [Setting up your first Azure environment](https://azure.microsoft.com/pt-br/free/)

The objective is to create a new Azure account.

Pre-requisites: Valid Microsoft account and credit card number. A Microsoft account can be created during the process, but it will also require a valid cell phone number.

### Project 3: [Setting up your first AWS environment](https://portal.aws.amazon.com/gp/aws/developer/registration/index.html?refid=em_127222)

The objective is to create a new Azure account.

Pre-requisites: Valid e-mail address and credit card number.

### Project 4: [Setting up projects in GitHub](https://docs.github.com/en/github/managing-your-work-on-github/creating-a-project-board)

The objective is to create a new GitHub project board, which can be linked to an existing repo.

After created, it looked like this: https://github.com/commskywalker/cloudskills-cloudnative-devops-bootcamp/projects/1

### Project 5: [Setting up your first GitHub Action](https://docs.github.com/en/actions/learn-github-actions/introduction-to-github-actions)

The objective is to create a new GitHub Action, which is a kind of CI/CD pipeline, that can also be used to deploy code in different cloud platforms, by the use of plugins available in the marketplace.

After created, it looked like this: https://github.com/commskywalker/cloudskills-cloudnative-devops-bootcamp/actions/workflows/blank.yml

The build output is pretty much an echo a Hello, World! message.

![](https://user-images.githubusercontent.com/57694018/108557242-0e657f80-72d7-11eb-83a6-63e2ff7c1780.PNG)