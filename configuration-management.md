# Configuration Management

## Linux

  * legacy puppet 3 for legacy systems

  * Use [ansible](https://github.com/ucopacme/herd/wiki/ansible) to configure OS and Applications
  
  * Use [packer](https://github.com/ucopacme/herd/wiki/packer) to build standard images with our default ansible
    roles. Store packer templates in git.

  * Use [AWS systems manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)

  * Encrypt custom amis

## Windows

  * puppet for legacy systems

## AWS

  * Control configuration state with [AWS control tower (preview)](https://aws.amazon.com/controltower/)

  * Record configuration state with [AWS config service](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

  * Deploy infrastructure as code using [AWS cloud formation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

  * store code that creates cloudformation in git

  * store parameters in [secrets manager](https://aws.amazon.com/secrets-manager/) or
  [parameter store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-paramstore.html)

