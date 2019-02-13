
# THIS IS A DRAFT!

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

### We allocate accounts to fit into a [secure cross account application delivery scheme](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)

#### Dev

  Devs and Ops have admin rights in this account.

    * with great power comes great responsibility

    * if you're not sure about what you're doing ask for guidance

    * generally you should restrict access to your poc efforts to our on prem
    network

      * Creating security group ingress 0.0.0.0/0? Don't do it!

      * don't know what that means? ask!

#### Tools

  Devs have limited/read-only role in tools account. Ops has admin role.

#### Test/Prod

  Dev and Ops team have limited/read-only role

### Account conventions and services

  Accounts come with certain default configurations

#### DNS

  We have a root level hosted zone in AWS. Accounts generally inherit a hosted
  zone of the from $accountname.$roothostedzone. The central hosted zone is
  responsible for managing the propagation of NS records for 
  $accountname.$roothostedzone

#### Tags

  Useful tags should be deployed, cf
  [tagging strategy](https://aws.amazon.com/answers/account-management/aws-tagging-strategies/)
  Consider the use of a namespace if you have a tag standard you want, eg
  mytags: so that you can isolate your mytags from yourtags.

#### Billing

  Set a budget and know what you're spending! Look at the Billing and think about how to reduce
  cost. We should have a billing alert that notifies account owners when
  they're likely to overspend. Tags should be in place to estimate cost per
  service, application, team, env, etc.

#### Cloudtrail

  Cloudtrail must be enabled in all regions and shipped with checksums to a
  central S3 bucket.
