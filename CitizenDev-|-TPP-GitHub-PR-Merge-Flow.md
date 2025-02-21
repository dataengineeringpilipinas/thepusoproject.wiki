# The Puso Project (TPP) GitHub PR Merge Flow

## Prerequisites
* VScode
* Python
* Git
* Github Profile
* Ask DEP to add your GitHub profile to The Puso Project repo

_Note: Flask app ang TPP project pero sa ngayon, hindi na kailangan to run the app locally, sundan niyo lang steps sa ibaba just to experience the PR merge flow._

## Step A: Pag-raise ng Issue

1. Go to our project [repository](https://github.com/dataengineeringpilipinas/thepusoproject).

![image](https://github.com/user-attachments/assets/3ac319a7-f524-4221-9830-2bdcb7efa64c)

2. Raise an issue by clicking 'Issues' then 'New Issue' like so:

![image](https://github.com/user-attachments/assets/5c4247e4-407f-40cd-b967-39ddb02b2f3d)

3. Populate issue details and click 'Create.

![image](https://github.com/user-attachments/assets/8bd416a7-fb0c-4a41-8951-2b6ee3061f7f)

4. Issue number will then be created. Keep this number as it will be used later. 

![image](https://github.com/user-attachments/assets/79a79b3b-81ce-4cbf-baf9-c10d57a2da8b)


## Step B: Pag-clone ng remote GitHub repo sa local computer

1. From the repo's main page, click 'Code' then copy the HTTPS link to your clipboard.  

![image](https://github.com/user-attachments/assets/129cd346-981e-4876-a7ae-05a00ce5fd2f)

2. Then go to your machine, in command line, issue a git clone and paste the copied link from the preceding step. 

Command to copy a remote repo to your local computer: `git clone https://github.com/dataengineeringpilipinas/thepusoproject.git`

![image](https://github.com/user-attachments/assets/dfcc21bb-f7ca-4205-bbdb-9f7e07b5b405)


## Step C: Pag-create ng sarili nating local branch

1. At this point meron na dapat local copy of the TPP project. By default, nasa main branch ka ng codebase. Bago tayo mag-code, create muna ng separate branch para di maapektuhan yung main branch.

Command to show which branch you are currently on: `git branch`

![image](https://github.com/user-attachments/assets/cb010405-75c6-479a-89b6-34f7665c4887)

2. Remember the issue number we raised earlier? We will name the branch using that number so there is traceability of our changes. 

Ang standard na sinusunod natin sa feature branch name ay issue-<issue #>-shortdescription (e.g. issue-36-test-pr-flow)

Command to show which branch you are currently on: `git checkout -b issue-36-test-pr-flow`

![image](https://github.com/user-attachments/assets/473d96d6-99ed-4874-b232-09e1ac1821f2)


## Step D: Actual code changes

1. At this point, pwede na nating i-code ang changes na na-assign sa atin. Sa ngayon, subukan niyo lang idagdag ang pangalan niyo at linkedin profile sa datatable link under /templates/sandbox.html then save your work like so:    

![image](https://github.com/user-attachments/assets/c2cbff37-f91a-4c25-805c-20cc57e53c20)

2. At this point, mapapansin niyo na pag git status command, na yung code changes na ginawa niyo hindi pa siya naco-commit. 

Command to show which branch you are currently on: `git checkout -b issue-36-test-pr-flow`

![image](https://github.com/user-attachments/assets/7d8b9176-7ddd-48a4-9af3-0a5a6166b26f)
 

## Step E: PR (Pull Request) Submission 

1. At this point ready na tayo ipasa ang ating trabaho. 

2. Madalas pag nagpapasa ng trabaho, we do the "Git Dance" =). Typically, eto yung tatlong steps. Add, Commit, Push. See below. 

3. Git Add
`git add .`

4. Git Commit 
`git commit -m "Issue 36 Test GitHub PR Flow"`

5. Git Push
git push --set-upstream origin <branch name>
`git push --set-upstream origin issue-36-test-pr-flow`
![image](https://github.com/user-attachments/assets/07d59537-3431-4b23-8a22-b56f0fc80432)

6. Pag na-click niyo yung hyperlink na lalabas after ng push, mago-open sa browser ang 'Open a pull request' page as shown below in the next step.  
![image](https://github.com/user-attachments/assets/ed97803d-1a21-45bb-8be1-0264d79d7cdd)

7. Sa 'Open a pull request' page, we have a pre-defined template para maintidihan ng team kung ano ang ipinapasa mong trabaho. 
![image](https://github.com/user-attachments/assets/85f570f6-866f-4cec-b177-ed4de434132c)

8. May magrereview ng PR merge request mo para i-merge. 
![image](https://github.com/user-attachments/assets/3e05abf3-bc37-4036-9a85-d34139193d5b)
 
That's it! You have made your very first GitHub contribution to a project. =)

## Step F: Branch Deletion (both in GitHub and Local) 
1. In GitHub: You may be prompted to delete the branch withing GitHub
![image](https://github.com/user-attachments/assets/6f89cea0-0e75-44c9-8345-e6a8e53e6e47)

2. Local: Check niyo muna kung nasaang branch kayo.  
![image](https://github.com/user-attachments/assets/2d7a4c12-b53c-4b99-b485-59dbc5fb819f)

3. Local: Lipat kayo sa Main branch 
Command: `git checkout main`
![image](https://github.com/user-attachments/assets/e58e826e-addf-482c-b27a-c4c1257a8bce)

4. Local: Pwede ng i-delete yung branch
Command: `git branch -d issue-36-test-pr-flow`
![image](https://github.com/user-attachments/assets/6fb2dc1f-8be1-44a0-9cf4-37023b5834c9)

5. Ngayon nasa Main branch na kayo dahil wala na yung other branch. 

6. Pwede na ulit mag git pull para kuning yung bagong version ng main from GitHub para laging updated ang local copy niyo in case may ibang programmer na nag-update ng main. 
![image](https://github.com/user-attachments/assets/e5e4ac35-98fe-40df-9372-fc33ebad5e64)
 
That's it! =) Just repeat the process. 

**Related Video**  
[How Git Works: Explained in 4 Minutes](https://youtu.be/e9lnsKot_SQ?feature=shared)

### About the Author 

[Engramar Bollas](https://au.linkedin.com/in/engramarbollas)<br/>
Moderator, DEP

Meet Engramar (Bong) from our Digital Arm. Engramar's raison d'être is to serve. He is driven by service and guided by servant leadership principles. With nearly thirty years of IT experience spanning Asia, the Middle East, and Australia, he possesses extensive expertise in software development and support. Currently, he serves as a Senior Professional Services Consultant at GBG, while also directing Code.Sydney and moderating at Data Engineering Pilipinas, community groups that support novice technologists and assist non-profits and charities. In addition to his IT work, Engramar is a Justice of the Peace in New South Wales. He holds a degree in Mathematics major in Computer Science, from the Pontifical and Royal University of Santo Tomas in Manila.



