Amazon Web Services
===================

Amazon Web Services (AWS_) is a global compute services provider

    .. _AWS: https://aws.amazon.com/

Want to be a good AWS rancher?
------------------------------

Respect the wellArchitected_ frame work provided by AWS.

    .. _wellArchitected: https://aws.amazon.com/architecture/well-architected/

Where do we graze our cattle?
-----------------------------

AWS has regions_ distributed across the globe. Our default region is us-west-2
(oregon) because it's cheap and fast. us-east-1 is our second choice because it
always has the services running in us-west-2. We typically try to use all
availibility zones within a region for durability of applications.

    .. _regions: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html

How do we protect the herd?
---------------------------

.. note:: EVERYTHING is code!   Say it again! EVERYTHING is code!

Developer Tools
^^^^^^^^^^^^^^^

  * Use the codecommit_ git_ service provided by AWS  or github_

    .. _codecommit: https://aws.amazon.com/codecommit/
    .. _git: https://git-scm.com/
    .. _github: https://github.com/

  * Use the native AWS continuous integration continuous delivery services
    codepipeline_ and codebuild_

    .. _codepipeline: https://aws.amazon.com/codepipeline/
    .. _codebuild: https://aws.amazon.com/codebuild/

  * Use the online AWS ide service cloud9_

    .. _cloud9: https://aws.amazon.com/cloud9/

Management
^^^^^^^^^^

  * Use the free cloudformation_ service provided by AWS to build AWS
    infrastructure 

  .. _cloudformation: https://aws.amazon.com/cloudformation/

    * cloudformation templates (cft) build aws infrastructure as stacks

      * A few things can not be created via cft, but most everything can

        * use python boto_ or awscli_ for these exceptions

        .. _boto: https://github.com/boto/boto
        .. _awscli: https://aws.amazon.com/cli/

    * Use python code to create cft with troposphere_

    .. _troposphere: https://github.com/cloudtools/troposphere

    * Use python code to orchestrate cft creation and deployment with sceptre_

    .. _sceptre: https://sceptre.cloudreach.com/latest/docs/index.html

    * cloudformation stacks should have useful outputs

  * Log all AWS api calls with AWS service cloudtrail_

    .. _cloudtrail: https://aws.amazon.com/cloudtrail/

  * If it moves log it! Log everything to AWS service cloudwatch_ or s3_

    .. _cloudwatch: https://aws.amazon.com/cloudwatch/
    .. _s3: https://aws.amazon.com/s3/

  * Record and enforce configuration state in each AWS region with the AWS
    service config_

    .. _config: https://aws.amazon.com/config/

  * Create accounts within AWS service organizations_ and use
    ServiceControlPolicies_ to limit services as needed

    .. _organizations: https://aws.amazon.com/organizations/
    .. _ServiceControlPolicies: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html

  * Use systemsManager_ AWS service to manage all ec2 instances
    
    .. note:: this can also be used for on prem vms!

    .. _systemsManager: https://aws.amazon.com/systems-manager/


Networking
^^^^^^^^^^


  * Record network traffic in every VPC with the AWS service flowlogs_

    .. _flowlogs: https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/flow-logs.html

  * use AWS DNS service route53_

  .. _route53: https://aws.amazon.com/route53/

    * ucop-its account contains the nameserver records for devops.ucop.edu and
      universityofcalifornia.devops.ucop.edu

    * Hosted zone subdomains of devops.ucop.edu must have a NS record in ucop-its

    * Hosted zone for accounts follows .$team-$env.devops.ucop.edu convention

Security, Identity & Compliance
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Use native AWS security, identity and compiance services:


  * Store secrets in AWS service SecretsManager_

    .. _SecretsManager: https://aws.amazon.com/secrets-manager/

  * Analyse cloudtrail, network traffic and DNS activity with the AWS service
    guardduty_

    .. _guardduty: https://aws.amazon.com/guardduty/

  * Scan ec2 instances with AWS service inspector_

    .. _inspector: https://aws.amazon.com/inspector/

  * Scan s3 contents with macie_

    .. _macie: https://aws.amazon.com/macie/

  * Access to AWS should use AWS SingleSignOn_ service based on our corporate
    Active Directory service using IdentityFederation_

    .. _SingleSignOn: https://aws.amazon.com/single-sign-on/
    .. _IdentityFederation: https://aws.amazon.com/identity/federation/

  * Use the native AWS CertificateManager_ service for public and private certs

    .. _CertificateManager: https://aws.amazon.com/certificate-manager/

    * Non production application endpoints are allowed to use wildcard certificates
    * Production applications would have a dedicated cert created for $application.ucop.edu

  * Encrypt everything using AWS service KeyManagementService_ 

    .. _KeyManagementService: https://aws.amazon.com/kms/
