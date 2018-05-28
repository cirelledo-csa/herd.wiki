Amazon Web Services
===================

[AWS](https://aws.amazon.com/) is a global compute services provider


Guidance
--------

Use the [Well Architected framework](https://aws.amazon.com/architecture/well-architected/)
provided by AWS.

Where
-----

AWS has [regions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html)
distributed across the globe. Our default region is us-west-2 (oregon) because
it's cheap and fast. us-east-1 is our second choice because it always has the
services running in us-west-2. We typically try to use all availibility zones
within a region for durability of applications.

How
---

Use services whenever you can.

.. note:: EVERYTHING is code!   Say it again! EVERYTHING is code!

Developer Tools
^^^^^^^^^^^^^^^

  * Use the [codecommit](https://aws.amazon.com/codecommit/) 
  [git](https://git-scm.com/) service provided by AWS 

  * Use the native AWS continuous integration continuous delivery services
    [codepipeline](https://aws.amazon.com/codepipeline/] and
    [codebuild](https://aws.amazon.com/codebuild/)

  * Use the online AWS ide service [cloud9](https://aws.amazon.com/cloud9/)


Management
^^^^^^^^^^

  * Use the free [cloudformation](https://aws.amazon.com/cloudformation/)
  service provided by AWS 

    * Cloudformation templates (cft) build aws infrastructure as stacks

      * A few things can not be created via cft, but most everything can

    * use [python/boto](https://github.com/boto/boto) or
      [aws cli](https://aws.amazon.com/cli/) for these exceptions

    * Use python code to create cft with
      [troposphere](https://github.com/cloudtools/troposphere)

    * Use python code to orchestrate cft creation and deployment with
      [sceptre](https://sceptre.cloudreach.com/latest/docs/index.html)

    * Cloudformation stacks should have useful outputs

  * Log all AWS api calls with AWS service
    [cloudtrail](https://aws.amazon.com/cloudtrail/)

  * If it moves log it! Log everything to AWS service
    [cloudwatch](https://aws.amazon.com/cloudwatch/) or
    [s3](https://aws.amazon.com/s3/]

  * Record and enforce configuration state in each AWS region with the AWS
    service [config](https://aws.amazon.com/config/)

  * Create accounts within AWS service [organizations](https://aws.amazon.com/organizations/)
    and use [service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html)
    to limit services as needed

  * Use [systems-manager](https://aws.amazon.com/systems-manager/) AWS service
    to manage all ec2 instances

Networking
^^^^^^^^^^


  * Record network traffic in every VPC with the AWS service
    [flow-logs](https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/flow-logs.html)

  * use AWS DNS service [route53](https://aws.amazon.com/route53/)

    * ucop-its account contains the nameserver records for devops.ucop.edu and
      universityofcalifornia.devops.ucop.edu

    * Hosted zone subdomains of devops.ucop.edu must have a NS record in ucop-its

    * Hosted zone for accounts follows .$team-$env.devops.ucop.edu convention

Security, Identity & Compliance
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Use native AWS security, identity and compiance services:

  * Store secrets in AWS service
    [secrets-manager](https://aws.amazon.com/secrets-manager/)

  * Analyse cloudtrail, network traffic and DNS activity with the AWS service
    [guardduty](https://aws.amazon.com/guardduty/)

  * Scan ec2 instances with AWS service
    [inspector](https://aws.amazon.com/inspector/)

  * Scan s3 contents with [macie](https://aws.amazon.com/macie/)

  * Access to AWS should use AWS [single sign
    on](https://aws.amazon.com/single-sign-on/) service based on our corporate
    Active Directory service using [identity
    federation](https://aws.amazon.com/identity/federation/)

  * Use the native AWS [certificate manager](https://aws.amazon.com/certificate-manager/)
    service for public and private certs

    * Non production application endpoints are allowed to use wildcard certificates
    * Production applications would have a dedicated cert created for $application.ucop.edu

  * Encrypt everything using AWS service [key management
    service](https://aws.amazon.com/kms/)
