# GIT

* For the love of everything holy and dear please write code and store it in
git.

* codecommit is AWS git service. Here's how to create a repo:

  ```
  aws codecommit create-repository --repository-name "my-app" --repository-description "my app details..."
  ```

* If you're using codecommit make sure git is configured to use your aws
  credentials:

  ```
  git config --global credential.helper '!aws codecommit credential-helper $@'
  git config --global credential.UseHttpPath true
  ```

* If you're using cloud9 make sure git is configured with your identity:

  ```
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
  ```

Otherwise it will appear the cloud9 instance is making commits.

* install jq ( a json parser)

  ```
  sudo yum install jq -y
  ```

* here's how to clone repo using the http clone url, also available in
  [console](https://us-west-2.console.aws.amazon.com/codesuite/codecommit/repositories?region=us-west-2):

  ```
  git clone `aws codecommit get-repository --repository-name my-app | jq -r .repositoryMetadata.cloneUrlHttp`
  ```

* here's how to set remote to existing repo:

  ```
  git remote add origin "https://git-codecommit.us-west-2.amazonaws.com/v1/repos/my-app"
  ```

* Start with README.md at the root of new repo

  ```
  cd my-app;echo "# My Project purpose" > README.md
  git add README.md
  git commit -m "initial project commit" README.md
  git push
  git log -p
  ```

* [cheat sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet/)
