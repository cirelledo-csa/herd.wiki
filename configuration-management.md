# Configuration Management


# VMS/EC2

## Build

  * Use [packer](https://github.com/ucopacme/herd/wiki/packer) or similar in a
  CI/CD pipeline to create immutable images. Store packer templates in git.

  * Use [ansible](https://github.com/ucopacme/herd/wiki/ansible) or similar to configure OS and Applications

  * Encrypt images

  * Install [Amazon Systems manager](https://github.com/ucopacme/herd/wiki/SystemsManager)

  * Install a logging agent that sends logs to S3 - many ways to do this, EG [fluentd](https://www.fluentd.org/)

## Run

  * Use [AWS systems manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) (Hint) [Howto SSM](https://github.com/ucopacme/herd/wiki/SystemsManager)

  * Legacy puppet 3 for legacy Linux systems until it can be deprecated with something better

  * ??? Windows hosts ???

  * Deliver images as instances running your app(s) with a CI/CD pipeline.


# Containers

## Build

  * Build immutable containers from code stored in git with a CI/CD pipeline.

  * Store images in a secure repository, EG [Amazon Elastic Container Registry](https://aws.amazon.com/ecr/).

## Run

  * Deploy images as containers with a CI/CD pipeline.

# Serverless

## Run

  * Deliver functions via CI/CD pipeline.
