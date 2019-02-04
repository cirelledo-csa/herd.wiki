# GIT

* For the love of everything holy and dear please write code and store it in
git.

* If you're using cloud9 make sure git is configured with your identity:

  ```
  git config --global credential.helper '!aws codecommit credential-helper $@'
  git config --global credential.UseHttpPath true
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
  ```

Otherwise it will appear the cloud9 instance is making commits.

* [cheat sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet/)
