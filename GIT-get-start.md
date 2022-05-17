# Case 1: Remote has a repository-branch. 
You joined late and get involved in the project. 
Now you want to pull and get the copy in your local.

**->Install git:**

`sudo apt update`

`sudo apt install git`

`git --version`



->**login(git login)**

`git config --global user.name "Your Name"`

`git config --global user.email "youremail@domain.com"`

(
Note: To edit this file, you can use a text editor such as nano: nano ~/.gitconfig
[user]
  name = Your Name
  email = youremail@domain.com

**How to log out:**

`git config --global --unset user.name`

`git config --global --unset user.email`

`git config --global --unset credential.helper`

Unset all your global settings in one command: `git config --global --unset-all`



**How to check my git username,email and password:**

`git config --global user.name`

`git config --global user.email`

`git config --global user.password`


**List all username & email:**

`git config --global --get user.name`

`git config --global --get user.email`
)

**->Get start:**

A. Start from scratch:

Create your project folder. Open console inside your project folder and 

`git init`

`git add <filename>` (for a specific file) or 

`git add .` (for all files) or 

`git add <startOfFileName*>` (for a specific category of files)

`git commit -m "<commit-message>"`

`git remote add origin 'your_github_repository_url.git'`

`git push -u origin master`


B. Fetch from existing:

`git clone https://gitlab.com/<path-to-the-repo>.git`

`username`

`password`




