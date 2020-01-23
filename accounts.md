# Amazon Web Services Accounts and Roles - 

## We use [AWS Organizations Service](https://aws.amazon.com/organizations/)

to aggregate accounts for economies of scale

### We run all major work loads in a single organization with EDP

to save $$$

### We may run a secondary "test" organization

to test out organization features, scp, etc, 

### We use Organizational Units (OU)

to separate tiers of accounts, eg dev vs test vs prod

### We have a coherent approach to services using [ServiceControlPolicies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html)

as guard rails to focus our efforts on what we need to do. Eg dev sandbox
accounts should be in an OU that prevents security group ingress from outside
our on prem cidr.

### We create and manage all accounts using [AWS Control Tower Service](https://aws.amazon.com/controltower/)

to create automated set-up of secure, well-architected environments (landing
zone with shared services and well defined development and product accounts)


### Root

  * Root account shall be owned by the _fill_in_the_blank team
  * email contact for root shall use $accountname@$roothostedzone

    * email will be forwarded to security team


  * Two factor authentication must be enabled for root using a hardware token
    owned by the _other_fill_in_the_blank team
  * Root useage shall be monitored and reported to security
  * Changes that require root should not be a burden
  * Routine changes that require root should be automated, eg increase max
  number of vpcs should happen quickly and with little effort

### Account requests

  New  accounts shall be requested through our central ticketing system.
  Requests must include Product Name, Product Owner, Account contacts, billing limit and
  environment (dev/test/prod/etc) 

#### Account names

  accounts are generally named after the team or product and environment,
  eg incredibles-dev would be the dev account for the incredibles team and killerapp-test
  would be the test account for the killerapp product. Environments are build, dev, test and
  prod. Product and Team names should be chosen by the development team with a preference for brevity.

#### Account contacts

  * Product owner - name and email, alias is best
  * Technical owner - name and email, alias is best

### Account types

Accounts should fit into the landing zone paradigm:

![landing zone](images/accounts.png)


Why?

* limit blast radius
* limit complexity within each account
* provide separation of duties
* provide separation of products
* provide easy cost per product/function
* provide function and product inventory
* portability of products
* product independence
* ease of product retirement

### Dev

#### DO NOT ASSUME THAT BECAUSE IT WORKS IN DEV THAT IT IS READY TO BE PUT IN PRODUCTION

Dev accounts are shared by a team to support their product development work.

Devs and Ops have admin rights in dev account.

  * with great power comes great responsibility

    * pay attention to cost

    * pay attention to security


  * not sure about what you're doing? ask for guidance. Ask your peers, Ask
    AWS.


  * generally you should restrict access to your poc efforts to our on prem
    network


    * Creating security group ingress 0.0.0.0/0? Don't do it!

      * unless you have to.

      * don't know what that means? ask!

#### Build

build account is a shared services account per team to support deployment of
their products to test/prod

Devs have limited/read-only role in build accounts. Ops has admin role.

#### Test/Prod

Dev and Ops team have limited/read-only role

### Application delivery

Allocate accounts to fit into a [secure cross account application delivery scheme](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)

* ![cross account deployment scheme](https://d2908q01vomqb2.cloudfront.net/7719a1c782a1ba91c031a682a0a2f8658209adbf/2017/05/08/CrossAccount-CI-CD.jpg)

* [cross account deployment details](https://aws-quickstart.s3.amazonaws.com/quickstart-trek10-serverless-enterprise-cicd/doc/serverless-cicd-for-the-enterprise-on-the-aws-cloud.pdf)

### Account Roles

#### Attach [AWS managed policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html)
to roles assumed by people according to their responsibilites:

    * Administrator
    * Billing
    * Database Administrator
    * Data Scientist
    * Developer Power User
    * Network Administrator
    * Security Auditor
    * Support User
    * System Administrator
    * View-Only User

### Account conventions and services

Accounts come with certain default configurations

#### Certficates

  [ACM](https://aws.amazon.com/certificate-manager/) should be used to create
  certificates for use with AWS infrastructure (eg load balancers)

#### Wild Card Certficates

  wild card ACM certificates for *.$hostedzone are allowed in non-production
  environments. This is provided for convenience to allow developers to create
  development endpoints without having to allocate certificates for each
  application in development. Production certs must have a valid cert for
  $app.fqdn

#### DNS

  We have a root level hosted zone in AWS. Accounts generally inherit a hosted
  zone of the form $accountname.$roothostedzone. The central hosted zone is
  responsible for managing the propagation of NS records for 
  $accountname.$roothostedzone

#### Tags

  Useful tags should be deployed, cf
  [tagging strategy](https://aws.amazon.com/answers/account-management/aws-tagging-strategies/)
  Consider the use of a namespace if you have a tag standard you want, eg
  mytags: so that you can isolate mytags from yourtags.
  
  Minimum account level tagging requirement:

  * owner

#### [Billing](https://console.aws.amazon.com/billing/home?#/)

  Set a budget and know what you're spending! Look at the Billing and think
  about how to reduce cost. create a billing alert that notifies account owners
  when they're likely to overspend. Tags should be in place to estimate cost
  per product, team, env, etc.

#### [Cloudtrail](https://aws.amazon.com/cloudtrail/)

  Cloudtrail must be enabled in all regions and shipped with checksums to a
  central S3 bucket.

#### [Security Hub](https://aws.amazon.com/security-hub/)

  shall be enabled, consult it and see what it has to say about your account.

#### [Trusted Advisor](https://console.aws.amazon.com/trustedadvisor/home?#/dashboard)

  Consult it. This is where you can see service limits.

#### [Support](https://aws.amazon.com/premiumsupport/faqs/)

Use it! Often. There is a significant cost to useful support (business level)
so consider the value it brings to an account. Generally dev accounts are the
best place to have business level support. Support can be turned on a la carte
in an emergency provided we have an efficient root access mechanism.
Alternatively we should consider enterprise support to have a uniform support
model.
