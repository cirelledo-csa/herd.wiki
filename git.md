# GIT
For the love of everything holy and dear please write code and store it in git.
Git is our default revision control system. github could be our default git
service provider.

* [cheat sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet/)

NOTE: You may have a pre-installed version of git. You an install GIT with:

      - brew install git 
## GitHub

We use GitHub as a central git repository to store code. This is free public git
service, outside of UCOP. We have a GitHub organization called ucopacme that
has various git repos for different projects.

Some repos are private but do NOT trust in the privacy of the repo to provide
security - keep all sensitive data in a secure location outside of git or your
local compute environment, eg secrets manager.

Each user must create a personal GitHub account:

 * Go to Github.com and create one.
 * Your personal GitHub account will be granted access to UCOP GitHub repositories  in the ucopacme organization for the projects/teams you are working on.
   
### ssh access keys

      - To create a key-pair, in a terminal type:   ssh-keygen  
      - Go to your personal GitHub site, click on your icon in the top right corner, select settings.. when the page opens. 
        Look to the left for SSH and GPG keys. Add your PUBLIC SSH key there. 
      - define a place on your filesystem you want to store all your GitHub repositories
          a) example: ~/github/$yourgithubusername/ucopacme/
          b) all GitHub repos will be cloned under the above directory structure
      -  clone the Repo needed for Cloud Custodian:
          a) git clone git@github.com:ucopacme/herd.git . (in your desired location above)


### Additional GitHub software:

 Install GH CLI utility  - wil allow you to integrate with the GitHub website
 via cli instead of using a browser.


      - Install:   brew install gh
 
 PRO TIP: create aliases for these commands in your ~/\.bashrc or ~/\.zshrc like the following: 

  You now just type pr <enter> and it reminds you of the syntax needed to do the job.


      -   alias  pr="echo gh pr create --title '   '   --body '    '"

  Common GH commands to use:


      - Check on a pull request status
          a) gh pr status
      - Create a pull request
          a) gh  pr create --title  ‘updating my cool terraform code’ --body ‘ please review’ 
      - Setup a CLI login to your personal GitHub account
          a) gh auth login
      -  To view all current Pull Requests in the GitHub organization
          a) gh pr list.   (Note: use -L flag to if create than 10 pull request  exist.  EG: gh pr list -L 50
      - To view the status of your relevant Pull Requests.
          a) gh pr status
      - To Comment on Pull Request
          a) gh issue comment 10 —body “It is 5 oclock somewhere”        
