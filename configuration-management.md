
# THIS IS A DRAFT!

# Configuration Management

## Linux

  * legacy puppet 3 for legacy systems

  * ansible/packer stored in git for ami creation in AWS

  * Use [AWS systems manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)

  * Encrypt custom amis

## Windows

  * puppet for legacy systems

## AWS

  * Record configuration state with [AWS config service](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

  * Deploy infrastructure as code using [AWS cloud formation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

  * store code and parameters that creates cloudformation in git

