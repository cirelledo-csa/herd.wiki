# Configuration Management

# Storage

Configuration Management should be stored in [git](https://github.com/cirelledo-csa/herd/wiki/git)

# Logging

Log all configuration changes somewhere else that's durable, auditable,
reliable and cheap, Hint:[S3](https://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html)

# Platform Preferences:

Services >> Serverless >> Containers >> Servers

# Services

## Run

* Deliver services via CD [pipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html).

# Serverless

## Run

* Deliver functions via CD [pipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html).

# Containers

## Build

* Build immutable containers from code stored in git with a CI/CD [pipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html).

* Use [ansible](https://github.com/cirelledo-csa/herd/wiki/ansible) or similar to create reuseable roles for application deployment.

* Store images in a secure repository, EG [Amazon Elastic Container Registry](https://aws.amazon.com/ecr/).

## Run

* Deploy images as containers with a CI/CD [pipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html).

# EC2

## Build

![Continuous Image integration](https://d2908q01vomqb2.cloudfront.net/7719a1c782a1ba91c031a682a0a2f8658209adbf/2017/06/21/ami-builder-diagram.png)

* Use [packer](https://github.com/cirelledo-csa/herd/wiki/packer) or similar in a
  CI/CD [pipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) to create immutable images. Store packer templates in git.

* Use [ansible](https://github.com/cirelledo-csa/herd/wiki/ansible) or similar to create reuseable roles for application deployment.

* Encrypt images

* Install [Amazon Systems manager](https://github.com/cirelledo-csa/herd/wiki/SystemsManager)

* Install a logging agent that sends logs to S3 - many ways to do this, EG
[cloudwatch]() or [fluentd](https://www.fluentd.org/)

## Run

* Use [AWS systems manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) (Hint) [Howto SSM](https://github.com/cirelledo-csa/herd/wiki/SystemsManager)

* Deliver images as instances running your app(s) with a CI/CD [pipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html).

## VMS aka Existing Legacy Systems

# Build
Golden vmdk

# Run
vmware

### Linux systems

Legacy puppet 3 is defacto standard until it can be deprecated with something better

### Windows systems

Some combination of [SCCM](https://www.microsoft.com/en-us/cloud-platform/system-center-configuration-managers) and GPO(Group Policy Objects), don't know if this a standard?
