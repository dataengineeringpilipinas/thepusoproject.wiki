# The Puso Project (TPP) GitHub PR Merge Flow

## Prerequisites
* VScode
* Python
* Git
* Github Profile
* Ask DEP to add your GitHub profile to The Puso Project repo

_Note: This is a Flask app but for this simple exercise, you do not have to run the app locally, just follow the steps below to edit a tiny part of the app just to experience the PR merge flow._

## Step A: Raising an issue

1. Go to our project [repository](https://github.com/dataengineeringpilipinas/thepusoproject).

![image](https://github.com/user-attachments/assets/3ac319a7-f524-4221-9830-2bdcb7efa64c)

2. Raise an issue by clicking 'Issues' then 'New Issue' like so:

![image](https://github.com/user-attachments/assets/5c4247e4-407f-40cd-b967-39ddb02b2f3d)

3. Populate issue details and click 'Create.

![image](https://github.com/user-attachments/assets/8bd416a7-fb0c-4a41-8951-2b6ee3061f7f)

4. Issue number will then be created. Keep this number as it will be used later. 

![image](https://github.com/user-attachments/assets/79a79b3b-81ce-4cbf-baf9-c10d57a2da8b)


## Step B: Getting a local copy of the remote GitHub repo

1. From the repo's main page, click 'Code' then copy the HTTPS link to your clipboard.  

![image](https://github.com/user-attachments/assets/129cd346-981e-4876-a7ae-05a00ce5fd2f)

2. Then go to your machine, in command line, issue a git clone and paste the copied link from the preceding step. 

Command to copy a remote repo to your local machine: `git clone https://github.com/dataengineeringpilipinas/thepusoproject.git`

![image](https://github.com/user-attachments/assets/dfcc21bb-f7ca-4205-bbdb-9f7e07b5b405)

3. At this point you now have a local copy of the TPP project. By default, you are in the main branch (i.e. the main codebase). Before we do any changes, we need to create a separate branch before applying the code changes assigned to us.

Command to show which branch you are currently on: `git branch`

![image](https://github.com/user-attachments/assets/cb010405-75c6-479a-89b6-34f7665c4887)

4. Remember the issue number we raised earlier? We will name the branch using that number so there is traceability of our changes. 











