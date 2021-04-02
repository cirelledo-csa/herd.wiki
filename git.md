# GIT
For the love of everything holy and dear please write code and store it in git.
Git is our default revision control system. github can be considered a default
git service provider.

## Install

You may have a pre-installed version of git. You can install git with:

```
brew install git 
```


## GitHub

We use GitHub as a central git repository to store code. This is free public git
service.

NOTE: GitHub repositories can be public or private but do NOT trust in the privacy of
a repo to provide security - keep all sensitive data in a secure location
outside of git and your local compute environment, eg secrets manager.

Each user must create a personal GitHub [account](https://github.com/join). Your
personal GitHub account will be granted access to repositories for the
projects/teams you are working on.
   
### Configuration

make sure git is configured with your identity:

  ```
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
  ```

Also make sure your identity in github is the same as above so that if you use
github via browser your commits will have the same identity.

### ssh access keys

Create a key-pair:   

```
ssh-keygen  
```

Go to your personal GitHub site:

 * click on your GitHub user icon in the top right corner
 * select settings and look to the left for SSH and GPG keys
 * add your PUBLIC SSH key (hint look for a file in ~/.ssh/yourpublickey that
   was created with ssh-keygen


### Directory Structure

It's helpful to define a place on your filesystem to store all your GitHub
repositories, eg ~/github/$yourgithubusername/. This is a personnal preference
and you should organize where you store local versions of repositories that
best suit the way you work. You should clone repositories you work on under the
directory structure you choose.

### Forking

You should create a fork of any organization repository you're working on.
There's a fork button on git repositories. You should work on your forked
version of an organization repository and make pull requests against the
organization repository.

### Cloning

```
git clone git@github.com:yourgithubuser/somerepo.git  ~/github/$yourgithubusername/
cd  ~/github/$yourgithubusername/
```

### Remotes

When working on forked versions of an organization repository you may want to
have the original repository set as a remote

```
git remote add mainRepo git@github.com:yourorganization/somerepo.git
```

This way you can fetch and merge the official organization repository into your
local forked version. You can fetch the official organization repo with:

```
git fetch mainRepo
```

You can merge the master branch of official organization repository into the 
current branch of your local forked version.

```
git merge mainRepo/master 
```

### Topic branches

create topic branches for the work you are doing

```
git checkout master
git checkout -b mytask
# write code, test, fail, fix, rinse and repeat until done
git status -u all .
git commit -m "fixes whirled peas" world-peace.sh
git push
```

### Pull Request

You can do this in the console but it's so much easier to do via cli...

### Additional GitHub software:

 gh CLI utility integrates with the GitHub website programatically instead of
 using a browser.


```
brew install gh
```
 
 PRO TIP: create aliases for these commands in your ~/\.bashrc or ~/\.zshrc like the following: 

 You now just type pr <enter> and it reminds you of the syntax needed to do the job.


```
 alias  pr="echo gh pr create --title '   '   --body '    '"
```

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

## [cheat sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet/)
