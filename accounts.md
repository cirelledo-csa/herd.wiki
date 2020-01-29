Thist is currently a **DRAFT!**

Deadline to convert from DRAFT to ACCEPTED STANDARD is **20200228**

Deadline to convert from ACCEPTED STANDARD to ENFORCED POLICY is **20201228**

Some ways to analyze this document:

* Are we asking the right questions?
* Will this document provide a structure we're happy using?
* Will our account strategy be consistent with [well architected framework](https://github.com/ucopacme/herd/wiki/architecture)?
* Is this document consistent with our [**Cloud Strategy Document**](https://github.com/ucopacme/herd/wiki/csd)?
* Will there be an [**exception process**](https://sp.ucop.edu/sites/its/apptech/enterprisearchitecture/Exception/Wiki%20Pages/Home.aspx)?
* Will there be a process to amend this document?
* How will this document be enforced?
* This account strategy and the accounts we manage are limited to necessary waste.
  Does our account standard create value for the business?

# Amazon Web Services Accounts

Why do we use AWS Accounts?

to deliver useful products

## Will we have an account [**strategy**](https://docs.aws.amazon.com/whitepapers/latest/cost-optimization-laying-the-foundation/aws-account-structure.html)?

Yes! as detailed in this document.

## Will we use a single [**AWS Account**](https://aws.amazon.com/account/)?

Surely you must be joking.

## Will we use a multi-account standard?

Yes! See below for details.

## Will we use [**AWS Organizations Service**](https://aws.amazon.com/organizations/) to manage our multi-account strategy?

Yes! for these benefits:

* Centralized management of all our AWS accounts
* Consolidated billing for all member accounts
* Grouping accounts into organizational units (OUs) with differentiated policies
  according to our OU tree.
* Standardized tags across resources in our organization's accounts
* Hierarchical grouping of our accounts to meet your budgetary, security, or compliance needs
* Control over AWS services and API actions that each account can access via
  SCP
* Integration and support for AWS Identity and Access Management (IAM) which provides granular control over users and roles in individual accounts.
* Integration with other AWS services
* Eventually consistent data replication

## How do we use Organization Service to govern use of AWS

via aggregated billing, organizational units, scp and centralized services

### Will we run all major work loads in a single primary organization with Education Discount Program (EDP)?

Yes! to save %11 on our bill!

## Who owns our EDP Organization?

TBD. Ops? Dev? DevOps?, DevSecOps?, DevSecFinOps? Do we use AWS as a utility for the
common good? Do we see it as infrastructure owned by ops? etc.

### Will we run a secondary low cost "test" organization?

TBD to test out organization features, scp, etc, in isolation from our primary EDP org. 

### Will we use [**Organizational Units (OU)**](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html)?

Yes!  to separate tiers of account.

We probably want to differentiate and roll out changes according to a
dev/test/prod paradigm

**Question how do we promote changes to an OU?**

![dev/test/prod paradigm?](images/devtestprod-ou.png)

However there are other OU strategies. Consider aligning OU to a [**billing
strategy**](https://aws.amazon.com/answers/account-management/aws-multi-account-billing-strategy/)


#### Have your OU and eat it. A Hybrid OU strategy

**Two Organizations:** org master account with EDP, low spend test org master account

* **EDP org Level 1 business OU tier:** biz1, biz2, etc

* **EDP org Level 2 environment OU tier** dev/test/prod

**Test org OU tree** may be undefined as we use it to experiment with OU
structure and governance.

**NOTE:** We will start with a single tier 1 business OU under our master EDP  but structure it so we can host
future business under our primary EDP master that may have different OU needs from the initial business tier.

### Will we have a coherent approach to services using [**ServiceControlPolicies**](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_about-scps.html)?

as guard rails to focus our efforts on what we need to do. Eg dev 
accounts should be in an OU that prevents security group ingress from outside
our on prem CIDR.

Deployment of scp shall follow our OU structure, first in our test org, then in
our EDP Org following  dev, test, prod promotion.

## What are the scp?

These are the bare minimum [**required**](https://docs.aws.amazon.com/controltower/latest/userguide/mandatory-guardrails.html)

This list will grow as we define and refine our control policy standards

## How do we decide if/how/what to modify scp?

TBD but there should probably be change management and a deployment method that
follows our dev/test/prod OU structure.

### Will we use [**AWS Control Tower Service**](https://aws.amazon.com/controltower/)?

TBD, to create automated set-up and governance of secure, well-architected environments (landing
zone with shared services and well defined development and product accounts)

### [**Why use Control Tower**](https://aws.amazon.com/controltower/faqs/)?

It's a supported service and the easiest way to set up and govern AWS at scale.
Specifically it provides:

#### Account Blueprints for

* identity management
* federated access to accounts
* centralized logging
* cross-account security audits
* workflows for provisioning accounts
* account baselines with network configurations

#### Automated ongoing policy management

* guardrails -  strongly recommended service control policies (SCPs)
* policy violation detection using AWS Config rules -  rules remain in effect as new accounts are created and applied to existing accounts
* summary report of how accounts conforms to our enabled policies.
* policy-level summaries of our AWS environment

#### Integrated dashboard

* provisioned accounts details
* guardrails enabled across our accounts
* account compliance status

### How will we manage Account Root?

  * Root account shall be owned by the _fill_in_the_blank team
  * email contact for root shall use $accountname@$roothostedzone

    * email for root will be forwarded to security and operations team


  * Two factor authentication must be enabled for root using a hardware token
    owned by the _other_fill_in_the_blank team
  * Root usage shall be monitored and reported to security
  * [**Changes**](https://docs.aws.amazon.com/general/latest/gr/aws_tasks-that-require-root.html) that require root should not be a burden

### How and when will we create accounts?

  New  accounts shall be requested through our central ticketing system.
  Requests must include Product Name, Product Owner, Account contacts, Team Name, OU, billing limit and
  environment (dev/test/prod/etc) as needed.

#### How will we name account aliases?

  accounts are generally named after the team or product and environment,
  eg

  * Logs could be the alias for the account that hosts logging function
  * incrediblesDev could be the dev account for the incredibles team
  * killerapp would be the account for the killerapp product.

  **NOTE:** we can create alias for accounts but we may want to abstract our account
  names from AWS alias, eg you probably can't create an account with alias
  "logs" and may have to give it a uniq name like acmeLogs.

  Team shared environments are build, dev and test and should have these as postfix.
  Product owners should choose Product and Team names with a preference for brevity.

#### Who shall be required account contacts?

  * Root owner - name and email, alias is best
  * Team owner - name and email, alias is best
  * (For product accounts) Product owner - name and email, alias is best

### What kind of account types shall we manage?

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

#### What are the accounts we'll manage?

##### Will we have core accounts?

Service based accounts owned by the central administration team that serve the
entire organization. Core accounts will be Org (master), Log, Net, Srv and Sec, see below for
details of what each account does.

**Names are generic to protect the innocent!**  Don't get hung up on names, we can have a name convention key:value food fight offline

**HINT:** create a central store of these names in some central place so we can enforce them.

**HINT:** that central place should be a service with programmatic api access, eg s3, dynamodb, git, secretsmanager or similar

**NOTE** There are no "environments" for core accounts, eg no logDev vs logProd, just Log, Sec, Net, Srv for core accounts.
Think of these core services as products with owners, which means the
core accounts could have supporting functions like any other development product

**Log account** 

* [**organization cloudtrail**](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
* [**config aggregator**](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)

TBD logs from cloudwatch, app, s3, load balancer, waf, etc logs

**Question** Do we use our logs? How? We should consider a service like
[**splunk**]( https://www.splunk.com) or [**datadog**](https://www.datadoghq.com/) to gain operational and security insight.
Do we want to build our own log analytics?...

**Net account** 

* [**transit gateway**](https://aws.amazon.com/transit-gateway/)
* [**direct connect**](https://aws.amazon.com/directconnect/)
* [**firewall manager**](https://aws.amazon.com/firewall-manager/)
* route 53 root level [**hosted zones**](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html)

**Org**

* [**master payer**](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
* [**billing service**]()
* TBD org control of [**services**](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrated-services-list.html)

**Sec**

* [**guard duty**](https://aws.amazon.com/guardduty/)
* [**detective**](https://aws.amazon.com/detective/)
* TBD [**macie**](https://aws.amazon.com/macie/)
* [**security hub aggregation**](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)

**Srv**

* [**IAM**](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
* TBD [**AD**](https://docs.aws.amazon.com/directory-service/)
* TBD [**Systems Manager**](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
* TBD [**SSO**](https://aws.amazon.com/single-sign-on/)
* TBD [**tag policies**](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html)
* TBD [**resource groups**](https://docs.aws.amazon.com/ARG/latest/userguide/welcome.html)
* TBD [**service quotas**](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html)
* TBD [**service catalog**](https://aws.amazon.com/servicecatalog/?aws-service-catalog.sort-by=item.additionalFields.createdDate&aws-service-catalog.sort-order=desc)
* TBD [**resource access manager**](https://aws.amazon.com/ram/)

####  How will we organize customer accounts and OU order?

TL;DR accounts fit into three OUs:

* [**dev**] where development teams develop their products
* [**test**] where development teams test their products
* [**prod**] where development teams deploy their products


See below for details of what each account does. As an example let's pretend we
support two teams in our primary EDP org:

* The most awesome development team who own products eeny and meeny.

* The business application development team who own products miny and moe.

The awesome and business teams request "mad" and "bad" as their respective team names.
These teams would each have 5 accounts supporting their teams and products.

![Lord of the OU](images/LordOfTheOU.png)

**Question: Do we really need dev per team? Can we have single dev account shared by all teams and products?**

**Question: Do we really need dev accounts? Can teams BYO/DIY dev?**

**Question: Do we really need build per team? Can we have single build account shared by all teams and products?**

**Question: Do we really need build? Can we use something else to deploy product endpoints?**

**Question: Do we really need test per team? Can we have a shared test for all teams and and products ?**

**Question: Do we really need test? Can we use dev to run non prod?**

**Question: Do we really need product accounts? Can we run all products in a shared account?**

**Suggestion: A team usually starts with a dev account and adds build/test/$product as needed.**

**Question: Do we want per developer sandboxes?** 
Maybe not initially but could be useful. EG work with a contractor on short lived project, make a developer sandbox in the test org and discard at completion of project.

### What is a Dev account?

dev accounts are for a development team. This is typically a shared environment
a team uses to work on their products.

Devs have admin rights in dev accounts.

  * with great power comes great responsibility

    * pay attention to cost

    * pay attention to security

    * clean up after yourself

    * having a hard time cleaning up? infrastructure as code is your friend


  * not sure about what you're doing? ask for guidance. Ask your peers, Ask
    AWS.


  * generally you should restrict access to your proof of concept efforts to our on prem
    network


    * Creating security group ingress 0.0.0.0/0? Don't do it!

      * unless you have to.

      * don't know what that means? ask!

**Do we manage and what are Build accounts?**

build accounts host team shared services to support deployment of their products
to pre-production and production environments. Services that could run in build are:

[**codepipeline**](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)

[**codebuild**](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)

[**elastic container registry (ecr)**](https://aws.amazon.com/ecr/)

[**cloudwatch logging**](https://www.amazonaws.cn/en/cloudwatch/)


Devs have limited/read-only role in build accounts. Ops have admin role.

**Do we manage and what are Test accounts?**

shared account that hosts all pre-production endpoints of a team's product.

* Dev and Ops team have limited/read-only role.
* Cross account role allows a build account to deploy and configure
  pre-production resources in test.

**Do we manage individual product accounts?**

Dedicated account for production endpoints

* Dev and Ops team have limited/read-only role.
* Cross account role allows a build account to deploy and configure resources in
  Product accounts.

**Question: Who creates cross account roles and how?**

**How do accounts fit into our OU mapping?**

##### Dev OU

Dev accounts

##### Test OU

Test accounts

##### Prod OU

Product, Core and Build Accounts

**HINT: think of test OU as dry run before promoting to Prod.** This implies *Test
accounts are preproduction environments that simulate production



### How do we deliver products?

tl;dr humans -> git <- pipeline -> resources

**Note** we use codecommit as an example of an easy to use and secure git service. It could be some other git service like github.

Allocate accounts to fit into a [**secure cross account application delivery scheme**](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)

The picture below delivers a product that runs as a lambda function, but it could be any AWS services, eg
3 tiered product using application load balancer, container based middleware and
rds backend data base.

![cross account deployment scheme](https://d2908q01vomqb2.cloudfront.net/7719a1c782a1ba91c031a682a0a2f8658209adbf/2017/05/08/CrossAccount-CI-CD.jpg)

enterprise cicd details [**here**](https://aws-quickstart.s3.amazonaws.com/quickstart-trek10-serverless-enterprise-cicd/doc/serverless-cicd-for-the-enterprise-on-the-aws-cloud.pdf)


### Account conventions and services

Accounts come with certain default configurations

#### Certificates

  [ACM](https://aws.amazon.com/certificate-manager/) should be used to create
  certificates for use with AWS infrastructure (eg load balancers)

#### Wild Card Certificates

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
  [**tagging strategy**](https://aws.amazon.com/answers/account-management/aws-tagging-strategies/)
  Consider the use of a namespace if you have a tag standard you want, eg
  mytags: so that you can isolate mytags from yourtags.
  
  Minimum account level tagging requirement:

  * owner

 **WARNING: ownership of accounts is non negotiable, we do not support orphaned
  accounts with no ownership**

####  Billing

  Look at the [**Billing**](https://console.aws.amazon.com/billing/home?#/)
  and think about how to reduce cost. create a billing alert that notifies
  account product owners when they're likely to overspend. Tags should be in
  place to evaluate cost per product, team, env, etc.  Set a budget and know
  what you're spending!

#### CloudTrail

[**Cloudtrail**](https://aws.amazon.com/cloudtrail/) must be enabled in all regions and shipped with checksums to a
  central S3 audit bucket.

#### Security

[**Security Hub**](https://aws.amazon.com/security-hub/), [**Guard Duty**](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) and [**Detective (preview)**](https://docs.aws.amazon.com/detective/latest/adminguide/what-is-detective.html)
  shall be enabled and aggregated in a core security account.
 Consult these services and see what they have to say about your accounts.
 Security is a shared responsibility and therefore everyone's concern.

#### Trusted Advisor

  Consult [**Trusted Advisor**](https://console.aws.amazon.com/trustedadvisor/home?#/dashboard).
  This is where you can see service limits. Ops should have a global view of
  service limits and capacity. Devs should know their service limits.

#### How do we control service level limits

TBD, would like to see self service of service limit with some approval process.

#### Support

is like voting - use [**Support**](https://aws.amazon.com/premiumsupport/faqs/)
early and often. There is a significant cost to useful support (business level)
so consider the value it brings to an account. Generally dev accounts are the
place where support is most useful. Support can be turned on a la carte in an
emergency provided we have an efficient root access mechanism.
Alternatively we should consider enterprise support to have a uniform support
model.

## Lessons Learned
We have used AWS for 3 years as of 12/2019.

### Production endpoints in Shared accounts are no good. 
### Imposing our org chart on AWS services is no good. 
### We mostly run 3 tier products.
### It's easy to spend stupid money in AWS.
### It's effective but chaotic to grant developers admin rights in "dev" accounts.
### Products built with pure AWS are awesome.
### Unmanaged and ungoverned AWS resources are technical debt.
### Governance, automation and reusable architecture are critical to our ability to scale.
### IAM is a pain
