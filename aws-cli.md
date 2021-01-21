# [aws cli](https://github.com/99designs/aws-vault)

AWS provides a handy cli that allows you to interact with most anything in aws

## MFA considerations

Generally we encourage the enforcement of mfa for human access to aws. This can
create some issues for programmatic access

## Install

```
brew install awscli
```

You may have to clobber aws cli binary installed by other methods with

```
brew link --overwrite  awscli
```

check with

```
which aws
aws --version
```
