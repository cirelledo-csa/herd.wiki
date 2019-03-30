# Amazon Web Services Accounts and Roles - 

## We create accounts using the  [AWS Organizations Service](https://aws.amazon.com/organizations/)

## We manage all accounts using [AWS Control Tower Service](https://aws.amazon.com/controltower/)

## We have a coherent approach to services using [ServiceControlPolicies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html)

## Root

  * Root account shall be owned by the security team
  * email contact for root shall use $accountname@$roothostedzone

    * email will be forwarded to security team


  * Two factor authentication must be enabled for root using a hardware token
    owned by the security team
  * Root useage shall be monitored and reported to security

#### Account requests

  New  accounts shall be requested through our central ticketing system.
  Requests must include Team Name, Account contacts, optional billing limit and
  environment (dev/test/prod/etc) 

#### Account names

  accounts are generally named after the team and environment, eg myteam-dev
  would be the dev account for myteam. Environments are dev, build, test and
  prod. Team names should be chosen by the team with a preference for brevity.

#### Account contacts

  * Account owner - name and email
  * Technical owner - name and email

## Account types

We allocate accounts to fit into a [secure cross account application delivery scheme](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)

### Dev


#### DO NOT ASSUME THAT BECAUSE IT WORKS IN DEV THAT IT IS READY TO BE PUT IN PRODUCTION


Devs and Ops have admin rights in dev account.

  * with great power comes great responsibility

    * pay attention to cost

    * pay attention to security


  * not sure about what you're doing? ask for guidance. Ask your peers, Ask
    AWS.


  * generally you should restrict access to your poc efforts to our on prem
    network


    * Creating security group ingress 0.0.0.0/0? Don't do it!

      * don't know what that means? ask!

#### Tools

  Devs have limited/read-only role in tools account. Ops has admin role.

#### Test/Prod

  Dev and Ops team have limited/read-only role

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
  zone of the from $accountname.$roothostedzone. The central hosted zone is
  responsible for managing the propagation of NS records for 
  $accountname.$roothostedzone

#### Tags

  Useful tags should be deployed, cf
  [tagging strategy](https://aws.amazon.com/answers/account-management/aws-tagging-strategies/)
  Consider the use of a namespace if you have a tag standard you want, eg
  mytags: so that you can isolate mytags from yourtags.
  
  Minimum tagging requirement:
  
  Tattoo all taggable infrastructure with:

  * team

  * app

  * env

#### [Billing](https://console.aws.amazon.com/billing/home?#/)

  Set a budget and know what you're spending! Look at the Billing and think
  about how to reduce cost. create a billing alert that notifies account owners
  when they're likelyto overspend. Tags should be in place to estimate cost
  per service, application, team, env, etc.

#### [Cloudtrail](https://aws.amazon.com/cloudtrail/)

  Cloudtrail must be enabled in all regions and shipped with checksums to a
  central S3 bucket.

#### [Security Hub](https://aws.amazon.com/security-hub/)

  shall be enabled, consult it and see what it has to say about your account.

#### [Trusted Advisor](https://console.aws.amazon.com/trustedadvisor/home?#/dashboard)

  Consult it. This is where you can see service limits.
