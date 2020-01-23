# Amazon Web Services


Amazon Web Services [AWS](https://aws.amazon.com/) is a global compute services provider

## Why use AWS Services?

 Because they are services! Generally any Amazon service that provides
 the technical requirements you need will probably be better than
 anything you build for reasons of:

  * availability
  * capability
  * consistency
  * convenience
  * cost
  * full stack integration
  * scale
  * standing on the shoulders of giants

Always use the native AWS services unless there is a compelling
technical reason not to. ~~This is how we're used to running this~~ is not a
compelling technical reason. Some examples are:

  * use [AWS RDS](https://aws.amazon.com/rds/) instead of deploying a database on ec2.

  * use [AWS developer tools](https://docs.aws.amazon.com/aws-technical-content/latest/aws-overview/developer-tools.html) tools for CI/CD.

  * use [AWS directory service](https://aws.amazon.com/directoryservice/) instead of deploying ldap on ec2.


## Want to be a good AWS rancher?

  * Respect the [well architected](https://aws.amazon.com/architecture/well-architected/) frame work provided by AWS.

  * Cattle not Pets aka [Immutable Cattle](https://martinfowler.com/bliki/ImmutableServer.html).

  * Treat infrastructure like it's software.

  * Don't rely on static resources.

## Where do we graze our cattle?

AWS has [regions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html)
distributed across the globe. Our default region is us-west-2 (oregon) because
it's cheap and fast. us-east-1 always has the services running in us-west-2.  
us-east-2 is probably also ok for DR. Use multiple availability zones within a
region for durability but remember availability can come at the expense of cost.


### Herd Management

#### RTFM

AWS is thoroughly [documented](https://docs.aws.amazon.com/index.html#lang/en_us)

  * Don't be shy about asking for advice.

    * Ask your peers.

    * Ask AWS for advice.

    * Second opinions can be of great help.


  * Don't assume you know everything about AWS Services.

    * There are too many and they continue to grow in breadth and depth with surprising new features.


#### Accounts

We want a multi account strategy that makes it easy for us to create and manage
will architected applications. Some issues to think about:

* blast radius
* separation of function
* product inventory
* cost allocation

##### Account creation and configuration

Use [AWS control tower](https://aws.amazon.com/controltower/) as the only way
to control account creation and configuration

* Record and enforce configuration state in each AWS region with 
 [AWS config service](https://aws.amazon.com/config/).
 * Create accounts within [AWS Organizations Service](https://aws.amazon.com/organizations/)
 * Use [ServiceControlPolicies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html)
 to limit services as needed.
 * We should probably have prod vs not prod organization

 * name accounts sensibly, $Product$Environment
 
 * tag accounts sensibly, $Product, $Environment, $Owner

 * Products map to Product owners, eg $Product@$HostedZone is an alias to a team
   led by a product owner

 * Use account name for root email contact $Product$Environment@$HostedZone

 * Create shared services account(s) for core functions like AD, logging,
   network, security, etc.

   * which account(s) hosts shared services?

 * run non production products in non production accounts

 * no sharing of accounts for separate production products

 * production products run in dedicated production accounts

   * restrict access to production accounts as much as possible
   * create a role that allows a build account to deploy production workloads
   * do NOT allow humans to directly change production workloads

     * grant developers access to change almost everything in a dev account
     * consider using burner poc accounts for poc  - burner accounts should be
       incinerated after some period of time
     * product owners/developers are responsible for what they create in their accounts
     * A central service build account should compile code and deploy versions
       of a product to target accounts
     * [cross account deployment details](https://aws-quickstart.s3.amazonaws.com/quickstart-trek10-serverless-enterprise-cicd/doc/serverless-cicd-for-the-enterprise-on-the-aws-cloud.pdf)

#### Infrastructure as code

  * Deploy all [AWS services](https://aws.amazon.com/) using
  [CloudFormation service](https://aws.amazon.com/cloudformation/). You read
  that right, use a service to deploy a service! This can lead to the
  interesting situation of using a service to deploy itself resulting in nested
  CloudFormation stacks.

  *  A few things can not be created via cloudformation, but most everything can

        * use [awscli](https://aws.amazon.com/cli/) for these exceptions.

  * Use code to orchestrate cloudformaton creation and deployment:

    * [Cloud Development Kit](https://docs.aws.amazon.com/cdk/latest/guide/home.html)

  * cloudformation stacks should have useful outputs

  * Store your cloudformation code in [git](https://git-scm.com/), eg:

    * [codecommit](https://aws.amazon.com/codecommit/)
    * [github](https://github.com/)


  * Store code that creates cloudformation in git

  * Store parameters in [secrets manager](https://aws.amazon.com/secrets-manager/) or
  [parameter store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-paramstore.html)


#### Logging

 * If it moves log it! Log everything to AWS an service:

   * [cloudwatch](https://aws.amazon.com/cloudwatch/)  
   * [s3](https://aws.amazon.com/s3/)


 * Log all AWS api calls in all regions of all accounts to an S3 bucket with [AWS cloudtrail service](https://aws.amazon.com/cloudtrail/)

   * you can replicate cloudtrail to multiple buckets if needed.
   * enforce cloudtrail checksum so you know the veracity of the logs.

### Networking

 * Record network traffic in every VPC with the [AWS flowlogs service](https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/flow-logs.html)

 * use [AWS DNS route53 service](https://aws.amazon.com/route53/)

   * use root hosted zones in a DNS account
   * delegate hosted zones for accounts $account-name.$hostedzoneroot


 * use [AWS Transit Gateway](https://aws.amazon.com/transit-gateway/) to
   centralize networking and provide a scalable consistent network architecture
   for all accounts.

   * which account host transit gateway?


 * use [AWS vpcs](https://aws.amazon.com/vpc/) to isolate applications

### Security, Identity & Compliance

Use native AWS security, identity and compiance services:

 * Hint, consult [AWS IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

 * mfa protection for everything (as much as possible)

    * root mfa protection with a hardware token stored in a secure locked
      location

    * log use of hardware token

    * mfa protection for all human assumed roles

 * Deploy  [AWS Security Hub](https://aws.amazon.com/security-hub) in all
   accounts and aggregate in central security account

   * ensure accounts are [CIS compliant](https://us-west-2.console.aws.amazon.com/securityhub/home?region=us-west-2#/standards/cis)


 * Store secrets in [AWS SecretsManager service](https://aws.amazon.com/secrets-manager/)

 * Analyse cloudtrail, network traffic and DNS activity with the [AWS guardduty service](https://aws.amazon.com/guardduty/)

 * Consult the [AWS trusted advisor service](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)

 * Scan ec2 instances with [AWS inspector service](https://aws.amazon.com/inspector/)

 * Scan s3 contents as needed with [macie](https://aws.amazon.com/macie/)

 * Access to AWS should use [AWS SingleSignOn service](https://aws.amazon.com/single-sign-on/) based on our
corporate Active Directory service using [IdentityFederation](https://aws.amazon.com/identity/federation/)

 * Use the native [AWS CertificateManager service](https://aws.amazon.com/certificate-manager/) for public and
 private certs

   * Non production application endpoints are allowed to use internal wildcard certificates

   * Production applications will have dedicated certs created for
     $your_app.$domain

   
 * Encrypt everything using [AWS Key Management service](https://aws.amazon.com/kms/)
