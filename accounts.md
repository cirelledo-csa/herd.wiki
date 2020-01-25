# Amazon Web Services Accounts

## We use [AWS Organizations Service](https://aws.amazon.com/organizations/)

to aggregate accounts for economies of scale

### We run all major work loads in a single primary organization with Education Discount Program (EDP)

to save $$$

### We will run a secondary low cost "test" organization

to test out organization features, scp, etc, in isolation from our primary EDP org. 

### We use Organizational Units (OU)

to separate tiers of accounts, eg dev vs test vs prod

We probably want to roll out changes according to our long established
dev/test/prod paradigm

![dev/test/prod paradigm?](images/devtestprod-ou.png)


However there are other OU strategies. Consider aligning OU to a billing
[strategy](https://aws.amazon.com/answers/account-management/aws-multi-account-billing-strategy/)

We may want to be able to host a secondary business team in our primary EDP organization so a business
focused OU strategy might be appropriate...

![business group](images/biz-ou.png)

#### Have your cake and eat it. Our Hybrid OU strategy

* Two top Tiers: org master account with EDP, low spend test org master account

* Tier 1: business Ous (biz1, biz2)

* Tier 2: team Ous (team1, team2)

* Tier 3: environment OUs (dev/test/prod)

NOTE: OU tree under test org may be undefined as we use it to experiment with OU
structure.

NOTE: We will start with a single tier 1 business OU under our master EDP but structure it so we can host
future business under our primary EDP master that may have different OU needs from the initial business tier.

### We have a coherent approach to services using [ServiceControlPolicies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html)

as guard rails to focus our efforts on what we need to do. Eg dev 
accounts should be in an OU that prevent security group ingress from outside
our on prem cidr.

Deployment of scp shall follow our OU structure, first in our test org, then in
our edp org following team's dev, test, prod promotion.

### We create and manage all accounts using [AWS Control Tower Service](https://aws.amazon.com/controltower/)

to create automated set-up of secure, well-architected environments (landing
zone with shared services and well defined development and product accounts)


### Root

  * Root account shall be owned by the _fill_in_the_blank team
  * email contact for root shall use $accountname@$roothostedzone

    * email for root will be forwarded to security and operations team


  * Two factor authentication must be enabled for root using a hardware token
    owned by the _other_fill_in_the_blank team
  * Root useage shall be monitored and reported to security
  * Changes that require root should not be a burden
  * Routine changes that require root should be automated, eg increase max
  number of vpcs should happen quickly and with little effort

### Account requests

  New  accounts shall be requested through our central ticketing system.
  Requests must include Product Name, Product Owner, Account contacts, Team Name, billing limit and
  environment (dev/test/prod/etc) 

#### Account aliases

  accounts are generally named after the team or product and environment,
  eg

  * Logs could be the alias for the account that hosts logging function
  * incrediblesDev could be the dev account for the incredibles team
  * killerapp would be the account for the killerapp product.

  NOTE: we can create alias for accounts but we may want to abstract our account
  names from AWS alias, eg you probably can't create an account with alias
  "logs" and may have to give it a uniq name like acmeLogs.

  Team shared environments are build, dev and test and should have these as postfix.
  Product owners should choose Product and Team names with a preference for brevity.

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

#### list of accounts

##### core accounts

Service based accounts owned by the central administration team that serve the entire organization.
Let's brand that team cat.

NOTE Names are generic to protect the innocent - don't get hung up names, we will have name convention key:value food fight
off line.

HINT: create a central store of these names in some central place so we can enforce them.

HINT: that central place should have programmatic api access, think s3,
dynamodb, git, secretsmanager, etc...

* org master - master payer, billing service, org control
look at these
[services](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrated-services-list.html)
that work with organizations and figure out if and where to best use
* log - organization cloudtrail, config aggregator, cloudwatch aggregator
* security - guard duty, detective, macie, security hub aggregation
* services - IAM/AD/systems manager/SSO/tag policies/service quotas/service
  catalog/resource access manager/
* network - transit gw, direct connect, firewall manager, route 53 root level hosted
  zones

NOTE there are no "environments" for core accounts, eg no logDev vs logProd, just Log, Sec, Net, Srv for core accounts
NOTE think of these core services as products with owners, which means the
core accounts could have supporting functions like any other development product


####  customer accounts

See below for details of what each account does. As an example let's pretend we
support a most awesome development team who owns 2 products, killer app
one and killer app two. this team requests "mad" as their team name and ka1,
ka2 for their product names. These would be the 5 accounts supporting the mad team's
two products:


* madDev
* madBuild
* madTest
* ka1
* ka2

NOTE: Do we really need test? Can we use dev to run non prod?
NOTE: A team usually starts with a dev account and then adds
build/test/$product as needed.

Do we want per developer sandboxes? Maybe not initially but could be useful. EG
work with a contractor on short lived project, make a developer sandbox and
discard at completion of project.

### Dev

dev accounts are for a development team. This is typically a shared environment
a team uses to work on their products.

#### DO NOT ASSUME THAT BECAUSE IT WORKS IN DEV THAT IT IS READY TO BE PUT IN PRODUCTION

Devs and Ops have admin rights in dev account.

  * with great power comes great responsibility

    * pay attention to cost

    * pay attention to security

    * clean up after yourself

    * having a hard time cleaning up? infrastructure as code is your friend


  * not sure about what you're doing? ask for guidance. Ask your peers, Ask
    AWS.


  * generally you should restrict access to your poc efforts to our on prem
    network


    * Creating security group ingress 0.0.0.0/0? Don't do it!

      * unless you have to.

      * don't know what that means? ask!

#### Build

build account is a shared services account per team to support deployment of
their products. Services that should run in build are:

*  codepipeline, codebuild, codedeploy
*  aggregator services like cloudwatch, logging, etc

Devs have limited/read-only role in build accounts. Ops have admin role.

#### Test

shared account that hosts all non production endpoints of a team's product.

* Dev and Ops team have limited/read-only role.
* Cross account role in these accounts allows the build account to deploy and configure resources.

#### $Product

Dedicated account for the production endpoints of a product

* Dev and Ops team have limited/read-only role.
* Cross account role in these accounts allows the build account to deploy and configure resources.

NOTE: Who creates cross account roles and how?

#### account types to OU mapping

##### Dev OU

*Dev accounts

##### Test OU

*Test accounts

##### Prod OU

$Product, core and *Build Accounts

NOTE: think of test OU as dry run before promoting to Prod. This implies *Test
accounts are preproduction environments that simulate production



### Application delivery

Allocate accounts to fit into a [secure cross account application delivery scheme](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)

* ![cross account deployment scheme](https://d2908q01vomqb2.cloudfront.net/7719a1c782a1ba91c031a682a0a2f8658209adbf/2017/05/08/CrossAccount-CI-CD.jpg)

* enterprise cicd details [here](https://aws-quickstart.s3.amazonaws.com/quickstart-trek10-serverless-enterprise-cicd/doc/serverless-cicd-for-the-enterprise-on-the-aws-cloud.pdf)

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

  NOTE: ownership of accounts is non negotiable, we do not support orphaned
  accounts with no ownership

#### [Billing](https://console.aws.amazon.com/billing/home?#/)

  Set a budget and know what you're spending! Look at the Billing and think
  about how to reduce cost. create a billing alert that notifies account
  product owners when they're likely to overspend. Tags should be in place to
  evaluate cost per product, team, env, etc.

#### [Cloudtrail](https://aws.amazon.com/cloudtrail/)

  Cloudtrail must be enabled in all regions and shipped with checksums to a
  central S3 bucket.

#### [Security Hub](https://aws.amazon.com/security-hub/), [Guard Duty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) and [Detective (preview)](https://docs.aws.amazon.com/detective/latest/adminguide/what-is-detective.html)
  shall be enabled, aggregated in the core security account.
 Consult these services and see what they have to say about your accounts.
 Security is a shared responsibility and therefore everyone's concern.

#### [Trusted Advisor](https://console.aws.amazon.com/trustedadvisor/home?#/dashboard)

  Consult it. This is where you can see service limits.

#### [Support](https://aws.amazon.com/premiumsupport/faqs/)

Use it! Often. There is a significant cost to useful support (business level)
so consider the value it brings to an account. Generally dev accounts are the
best place to have business level support. Support can be turned on a la carte
in an emergency provided we have an efficient root access mechanism.
Alternatively we should consider enterprise support to have a uniform support
model.
