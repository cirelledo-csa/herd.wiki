# Amazon Web Services Accounts

## Why do we use AWS Accounts?

* [x] to deliver secure, cost effective, efficient, reliable and useful products

## How do we use AWS Accounts to deliver secure, cost effective, efficient, reliable and useful products?

* [x] Through automation using a devsecops shared responsibility model

## What is a product team?

* [x] A product team is a group of people that support a product owned by a product
owner.
* [x] Be nice to them, they can make your bacon.

## Will we have an account [**strategy**](https://docs.aws.amazon.com/whitepapers/latest/cost-optimization-laying-the-foundation/aws-account-structure.html)?

* [x] Yes. As detailed in this document.

## How will our cloud strategy be enforced?

* [x] With automation using something like [**this**](https://github.com/ucopacme/herd/wiki/control-tower)
* [x] Through standard request [**process**](https://ucop.service-now.com/nav_to.do?uri=%2Fcom.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3D3c42453713a480503878dbf18144b072%26sysparm_link_parent%3D2ffeb239f0c67400dfe1ca4477ff8a68%26sysparm_catalog%3De0d08b13c3330100c8b837659bba8fb4%26sysparm_catalog_view%3Dcatalog_default).

## Will our account strategy be consistent with [**Well architected framework**](https://github.com/ucopacme/herd/wiki/architecture)?

* [x] Yes

## Will this document be consistent with our [**Cloud Strategy Document**](https://github.com/ucopacme/herd/wiki/csd)?

* [x] Yes

## Will our cloud strategy be consistent with [**Control Tower**](https://github.com/ucopacme/herd/wiki/csd)?

* [x] Yes by adopting the use of Control Tower [**ASAP**](https://github.com/ucopacme/herd/wiki/control-tower)

## What is the exception process?

* [x]  [**This. Good Luck!**](https://sp.ucop.edu/sites/its/apptech/enterprisearchitecture/Exception/Wiki%20Pages/Home.aspx)

## Why do we need an account strategy document?

* [x] To create ordered, reusable, governed, secure, cost effective, reliable and efficient
deployment of resources that create useful products. The alternative leads to poor hygiene.

## Will we use a single [**AWS Account**](https://aws.amazon.com/account/)?

* [x] No

## Will we use a multi-account strategy?

* [x] Yes

## Why use a multi-account strategy?

* [x] limit complexity for each product team
* [x] provide separation of product teams
* [x] provide easy cost per product team

## Will our account strategy provide applications inventory

* [x] NO, unless applications are placed in separate accounts

## Will our account strategy provide portability of applications?

* [x] NO, unless applications are placed in separate accounts

## Will our account strategy enforce application independence

* [x] NO, unless applications are placed in separate accounts

## Will our account strategy provide ease of application retirement

* [x] NO, unless applications are placed in separate accounts

## What is our multi-account strategy for product teams?

* [x] One type of account will be used to support product team's development
  efforts:
[**non-production**](https://github.com/ucopacme/herd/wiki/production#what-is-a-non-production-account) aka dev

## What is our multi-account strategy for hosting products in AWS?

* [x] Each product team has a dedicated [**product**](https://github.com/ucopacme/herd/wiki/production#what-is-a-product-account) account (aka prod, production) 
* [x] Products can only run in a dedicated product account
* [x] There can be flexibility in where product teams run their pre-production
endpoints, eg one team might want to deploy UAT/QA/STAGE versions of a
product in a product account to most closely simulate "production", others
might prefer to run these psuedo production versions in their dev or test
account.

## Will we support recharge?

* [x] NO! Accounts are single payer, we will not support recharge to more than one
payment stream for an account

## What is our multi-account strategy for core services?

* [x] Core shared services accounts will host core services (maintained by
cloud services teams) that support product teams/groups and their products. The
core services are Organization, Logging, Network, Shared Services and Security,
see below for details of what each core service provides.

### Who are the cloud services teams and what do they do?

* [x] The teams that maintain the core AWS services that support our organization.
* [x] Be nice to them, they can save your bacon.

### What products and services do the cloud services teams provide?

* [x] [**these**](https://github.com/ucopacme/herd/wiki/org#what-services-does-the-cloud-services-team-provide-to-manage-our-edp-organization)

### What do our core services look like? Something like this:

![picturethousandwords](images/accounts.png)

### Will we have a dedicated Log archive account?

* [x] Yes

### What services run in a Log archive account?

* [x] global audit trail [**organization cloudtrail**](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
* [x] global configuration state [**config aggregator**](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)

TBD other logs from cloudwatch, app, s3, load balancer, waf, etc

### What services run in a Network account?

* [x] Connect Virtual Private Clouds (VPCs) and on-premises networks to a single [**transit gateway**](https://aws.amazon.com/transit-gateway/)
* [x] Dedicated network connection from our data centers to AWS with [**direct connect**](https://aws.amazon.com/directconnect/)
* [x] Configure and manage firewall rules across our accounts and applications with [**firewall manager**](https://aws.amazon.com/firewall-manager/)
* [x] Central delegated route 53 root level [**hosted zones**](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html)


### Will we have a dedicated Organization Master Account?

* [x] Yes

### What services run in Organization Master account?

* [x] [**master payer**](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
* [x]  [**billing service**]()
* [x] The fewer service running in master organization account the better

### Will we have a dedicated Security account?

* [x] Yes

### What is a Security Account?

> An account maintained by the cloud services teams and dedicated to the security
of all accounts in the org. Security account(s) will need to be able to run
native AWS security services and access security related resources in all
accounts of our AWS organization. This may also require access for tools
the security teams uses that may run outside AWS. 


### What are (some of) the Security services?

Generally anything listed under the Security, Identity, & Compliance set of
services:  

* Security, Identity, & Compliance
* IAM
* Resource Access Manager
* Cognito
* Secrets Manager
* GuardDuty
* Inspector
* Amazon Macie
* AWS Single Sign-On
* Certificate Manager
* Key Management Service
* CloudHSM
* Directory Service
* WAF & Shield
* AWS Firewall Manager
* Artifact
* Security Hub
* Detective

Here are some choices we'll start with:

* [x] The security team can choose how to partition these services in different
  accounts. eg IAM in a dedicated shared service account separate from the Security account.
* [x] The security team may want to delegate some of these services, eg IAM or
  KMS.
* [x] Securely control access to AWS resources with [**IAM**](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
* [x]  Continuously monitor for malicious activity and unauthorized behavior to protect our AWS accounts and workloads with [**guard duty**](https://aws.amazon.com/guardduty/)
* [x] Analyze, investigate, and quickly identify root causes of potential
 security issues or suspicious activities with [**detective**](https://aws.amazon.com/detective/)
* [ ]  TBD machine learning to automatically discover, classify, and protect sensitive data in AWS [**macie**](https://aws.amazon.com/macie/)
* [x] Comprehensive view of our security state in AWS with [**security hub aggregation**](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)
* [x] Shared AWS resources within our AWS Organization with [**resource access manager**](https://aws.amazon.com/ram/)
* [x] [** Web Application Firewall, Sheild and Firewall Manager **](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html

### Will we have a dedicated Shared services account?

> [x] TBD

## Will we use AWS Organizations Service to manage our multi-account strategy?

* [x] Yes. We have a plan for that [**here**](https://github.com/ucopacme/herd/wiki/org)

### How and when will we create accounts?

* [x] product teams can request 1 development account with a name teamnameDev.
* [x] non development accounts are created as needed by the cloud services teams in
response to requests for services, eg deploy a test or production version of a
product.
* [x] New accounts shall be requested through this
[**form**](https://ucop.service-now.com/nav_to.do?uri=%2Fcom.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3D3c42453713a480503878dbf18144b072%26sysparm_link_parent%3D2ffeb239f0c67400dfe1ca4477ff8a68%26sysparm_catalog%3De0d08b13c3330100c8b837659bba8fb4%26sysparm_catalog_view%3Dcatalog_default).

### Account conventions and services

Accounts come with certain default configurations

#### Certificates

* [x] [ACM](https://aws.amazon.com/certificate-manager/) should be used as
needed to create certificates for use with AWS infrastructure (eg load balancers)

#### Wild Card Certificates

* [x] wild card ACM certificates for anything.$accountname.$roothostedzone are for
convenience to allow product teams to create non production endpoints without having
to allocate certificates for each application environment prior to production. Product certs
must have a valid cert for $product.fqdn

#### DNS

* [x] The cloud services team manages root level hosted zones in a central AWS network account.
* [x] The cloud services team will allocate delegated hosted zones of the form $accountname.$roothostedzone.
* [x] The central hosted zone is responsible for managing the propagation of NS
records for $accountname.$roothostedzone back to $roothostedzone

#### Tags

 Useful tags should be deployed, cf
 [**tagging strategy**](https://aws.amazon.com/answers/account-management/aws-tagging-strategies/)
 Consider the use of a namespace if you have a tag standard you want, eg
 mytags: so that you can isolate mytags from yourtags.

* [x]   Minimum account level tagging requirement:

* [x] Team

**WARNING: team ownership of accounts is mandatory and non negotiable, we do
not support orphaned accounts with no team ownership**

####  Billing

* [x] Cost containment is a shared responsibility and therefore everyone's concern.
* [x] Look at the [**Billing**](https://console.aws.amazon.com/billing/home?#/)
and think about how to reduce cost.
* [x] Create a billing alert that notifies
account product owners when they're likely to overspend.
* [x] Tags should be in place to evaluate cost per product, team, env, etc.
* [x] Set a budget and know what you're spending!

#### CloudTrail

* [x] [**Cloudtrail**](https://aws.amazon.com/cloudtrail/) must be enabled in all regions and shipped with checksums to a
 central S3 audit bucket.

#### Security

* [x] Security is a shared responsibility and therefore everyone's concern.
Account tenants should consult these services and see what they have to say about the accounts you use.
* [x] [**Security Hub**](https://aws.amazon.com/security-hub/) in a core security account.
* [x] [**Guard Duty**](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) in a core security account.
* [ ] [**Detective (preview)**](https://docs.aws.amazon.com/detective/latest/adminguide/what-is-detective.html) in a core security account.


#### Trusted Advisor

* [x] Consult [**Trusted Advisor**](https://console.aws.amazon.com/trustedadvisor/home?#/dashboard).
 This is where you can see service limits. Ops should have a global view of
  service limits and capacity. Devs should know their service limits.
* [x] Trusted Advisor does more at higher support levels. What is the value of
trusted advisor at higher support levels?

#### [Support](https://aws.amazon.com/premiumsupport/plans/)

* [x] Operations has a strong preference for business level support on any
  product account
* [x] Architecture encourages that support cases be created prior to production
* [x] We will evaluate use of support as compared to cost. We may choose to
  remove support where it isn't useful if the risk of the additional overhead
  of changing support level in an account is acceptable (you need root to
  change support level)
* [x] Cloud services and product teams will collaborate to determine the appropriate
support level for each account.
**NOTE:** Support is like voting - use [**Support**](https://aws.amazon.com/premiumsupport/faqs/)
early and often. There is a significant cost to useful support (business level)
so consider the value it brings to an account. Generally dev accounts are the
place where support is most useful. Support can be turned on a la carte in an
emergency provided we have an efficient root access mechanism.  Alternatively
we should consider enterprise support to have a uniform support model. This
should be a data driven decision instead of fud driven decision.

## Extra Undetermined Stuff

#### How do we control service level limits

TBD, would like to see self service of service limit with some approval process.

### What information is  required for an account?

> * A budget 
> * Support level 
> * Account contacts
> * Team Name


### What additional information is required for a product account?

> * Product Name
> * Product Owner

#### How will we name account aliases?

> accounts are named after the team or product and environment, eg:
>   * acmeLogs could be the alias for the account that the acme team uses to host logging function
>   * incrediblesDev could be the dev account for the incredibles team
>   * killerApp could be the account for the killer app product.
>   * Team environments are Build, Dev and Test and should be limited to these as the postfix to their account name/alias.
>   * Product owners should choose Product and Team names with a preference for brevity.

  **NOTE:** account name and  account alias should be the same

#### What are the required account contacts?

> * Root owner - name and email, alias is best
> * Billing- name and email, alias is best
> * Operations - name and email, alias is best
> * Security - name and email, alias is best
> * Team owner - name and email, alias is best
> * (For product accounts) Product owner - name and email, alias is best

#### What are the required account contacts for?

> [ ] TBD, please define

### What is an Organization Master Account?

> An account maintained by the cloud services teams and dedicated to the control
and governance of all accounts in the org.

## What is a product?

A useful service or application

## How do we decide who does what and in which account?

* [ ] Well architected products require a move away from manual operation to
automation which will require a change in the way we operate. This is the
[**way**](https://github.com/ucopacme/herd/wiki/production)

**NOTE** this won't happen overnight but it's a set of habits we should adopt
over time. Sooner rather than later.

## Will there be a process to amend this document?

TBD

## How will this document be managed?

TBD

## Where will this document be hosted?

TBD

## Who owns this document?

* [ ] Cloud Committee or CCOE ?

### What is a Log archive account?

> An account maintained by the cloud services teams and dedicated to the
aggregation of logs and meta data from every account in the org. It may be used
as the data source to provide insight to security, operational or product teams.

### What is a Network Account?

> An account maintained by the cloud services teams and dedicated to network
support services for accounts in the Org

### What is a Shared Services Account?

> An account maintained by the cloud services teams and dedicated to
providing supporting services for other accounts in the org.

### What services run in a Shared Services account?

* [**AD**](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html#choosing_an_option)
* view and control virtual machines with [**Systems Manager**](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
* centrally manage access to multiple AWS accounts and business applications and provide users with single sign-on access to all their assigned accounts and applications from one place with [**SSO**](https://aws.amazon.com/single-sign-on/)
* maintain consistent tags with [**tag policies**](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html)
* manage and automate tasks on large numbers of resources at one time with [**resource groups**](https://docs.aws.amazon.com/ARG/latest/userguide/welcome.html)
* view and manage our quotas from a central location with [**service quotas**](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html)
* manage catalogs of IT services approved for use on AWS with [**service catalog**](https://aws.amazon.com/servicecatalog/?aws-service-catalog.sort-by=item.additionalFields.createdDate&aws-service-catalog.sort-order=desc)
* share AWS resources within our AWS Organization with [**resource access manager**](https://aws.amazon.com/ram/)

* [x] The cloud services teams and Cloud Committee/CCOE will determine the optimal distribution
of core services to provide value to products, product owners and product teams.
**NOTE the distribution and allocation of core services could be split into
more refined accounts, eg maybe IAM/SSO/AD are grouped in one account dedicated
to iam type services while systems manager and resource groups are in another
account as they relate to ec2.
