This is currently a **DRAFT!**

Our ask of the cloud committee members (ccm) is that you work together as a team to
validate and improve this document so that we can convert it from a draft to a
proposal for a minimally viable account standard. First read this document
start to finish for context. Then go back and find the checked items that look
like:

> * [ ] let's do this

and resolve the open checkbox to something like one of the these:

 * [x] let's do this

 * [x] let's do it better this way

 * [x] Dumbest idea ever ~~let's do this~~

### Fictional sample ccm home work assignment:

#### What is a Developer Sandbox Account?

> * [ ] An account dedicated to a single human granted admin with a default $200
>   budget and 3 month life span. Account will be automatically terminated when
>   budget or life span is exceeded.

Here are two possible made up ccm responses:


#### A: What is a Developer Sandbox Account?

 * [x] **Not doing this!** ~~An account dedicated to a single human granted admin with a default $200
   budget and 3 month life span. Account will be automatically terminated when
   budget or life span is exceeded.~~
 * **NOTE:** Maybe not initially but could be useful. EG work with a contractor
on short lived project, make a developer sandbox in the test org and discard at
completion of project. Let's hibernate this idea and revisit in 2021.


#### B: What is a Developer Sandbox Account?

 * [x] Awesome idea! An account dedicated to a single human granted admin with
  an **unlimited budget** and **infinite life span**. Just seeing if
  you're paying attention!

### ccm team lead deliverables:

> * [ ] check all the check boxes (with amended content as needed) to provide
minimal viable account strategy proposal

> * [ ] List ordered top 10 most valuable things to do in the near future to establish our AWS
  account strategy. Explain their value. Think about opportunity cost, risk, etc.

> * [ ] valuable thing 1 to do

> * [ ] valuable thing 2 to do

> * [ ] valuable thing 3 to do

> * [ ] valuable thing 4 to do

> * [ ] valuable thing 5 to do

> * [ ] valuable thing 6 to do

> * [ ] valuable thing 7 to do

> * [ ] valuable thing 8 to do

> * [ ] valuable thing 9 to do

> * [ ] valuable thing 10 to do

> * [ ] Present this improved account strategy document to the cloud strategy owners (SO).

Now that you've accepted your mission, here are some questions you should be
asking as you crawl this document:

*  Broken English? Bad layout? Poor Flow? Please fix.
*  Are the questions well defined? Talk to an SO and get clarity.
*  Are there any issues we've missed as it relates to AWS account strategy?
   Talk to an SO and suggest additional question/answer to this doc.
*  Are the answers correct? Talk to an SO and suggest improvements.

General insecurities:

* Are we asking the right questions?
* Do we use data to answer questions?
* What is our definition of done?
* Will we have a minimally viable account standard?
* How do we measure the quality of our proposed account standard? Some starter
fuzzy metrics could be: Does our account standard create an environment we
enjoy using? Does it provide value to our organization? Suggest your own better
measurable metrics.

No pressure! Happy hunting.

![**this**](images/aws.png)

# Amazon Web Services Accounts

## Why do we use AWS Accounts?

> * [ ] to deliver secure, cost effective, efficient, useful products

## How do we use AWS Accounts to deliver secure, cost effective, efficient, useful products?

> * [ ] We will use a devsecops shared responsibility model

## What is a product?

A useful service or application

## What is a product team?

A product team is a group of people that support a product owned by a product
owner.

## How do we secure our AWS accounts?

> * [ ] We've got a plan for that [**here**](https://ucop.app.box.com/file/607526126938)

## How do we control cost in our  AWS accounts?  

> * [ ] We've got a plan for that [**here**](https://ucop.box.com/s/khb8enm4m3rl17pe6st81j4ha3nbaolb)

## How do we decide who does what and in which account?

> * [ ] Well architected products require a move away from manual operation to
automation which will require a change in the way we operate. This is the
[**way**](https://github.com/ucopacme/herd/wiki/production)

**NOTE** this won't happen overnight but it's a set of habits we should adopt
over time. Sooner rather than later.

## Will we have an account [**strategy**](https://docs.aws.amazon.com/whitepapers/latest/cost-optimization-laying-the-foundation/aws-account-structure.html)?

Yes! as detailed in this document.

## Will there be a process to amend this document?

TBD

## How will this document be enforced?

> * [ ] With no sense of humor using [**this**](https://github.com/ucopacme/herd/wiki/control-tower)

## How will this document be managed?

TBD

## Where will this document be hosted?

TBD

## Who owns this document?

Cloud Committee or CCOE

## Will our account strategy be consistent with [**Well architected framework**](https://github.com/ucopacme/herd/wiki/architecture)?

Yes

## Will this document be consistent with our [**Cloud Strategy Document**](https://github.com/ucopacme/herd/wiki/csd)?

Yes

## What is the exception process?

> * [ ] [**This. Good Luck!**](https://sp.ucop.edu/sites/its/apptech/enterprisearchitecture/Exception/Wiki%20Pages/Home.aspx)

## Why do we need an account strategy document?

> * [ ] To create ordered, reusable, governed, secure, cost effective and efficient
deployment of resources that create useful products. The alternative leads to poor hygiene.

## Will we use a single [**AWS Account**](https://aws.amazon.com/account/)?

> * [ ] Surely you must be joking.

## Will we use a multi-account strategy?

> * [ ] Yes!

## Why use a multi-account strategy?

* limit complexity within each account
* provide separation of duties
* provide separation of applications, products and functions
* provide easy cost per application/products/functions
* provide applications/products/functions inventory
* portability of applications/products/functions
* application/product/function independence
* ease of application/product/function retirement

## What is our multi-account strategy for product teams?

Three types of accounts will be used to support product teams:

> * [ ]  [**dev**](https://github.com/ucopacme/herd/wiki/production#what-is-a-dev-account) aka sandbox, poc
> * [ ]  [**build**](https://github.com/ucopacme/herd/wiki/production#what-is-a-build-account) aka team shared
  services, product deployment
> * [ ]  [**test**](https://github.com/ucopacme/herd/wiki/production#what-is-a-test-account)  aka pre-prod, qa, uat, staging

## What is our multi-account strategy for hosting products in AWS?

> * [ ] Each product has a dedicated [**product**](https://github.com/ucopacme/herd/wiki/production#what-is-a-product-account) (aka prod, production) account
> * [ ] A product can only run in a dedicated product account
> * [ ] There can be flexibility in where product teams run their pre-production
endpoints, eg one team might want to deploy UAT/QA/STAGE versions of a
product in a product account to most closely simulate "production", others
might prefer to run these psuedo production versions in their dev or test
account.

## What is our multi-account strategy for core services?

> * [ ] Core shared services accounts will host core services (maintained by
cloud services teams) that support product teams/groups and their products. The
core services are Organization, Logging, Network, Shared Services and Security,
see below for details of what each core service provides.

### Who are the cloud services teams and what do they do?

> * [ ] The product teams that maintain the core services that support our organization.
> * [ ] Be nice to them, they can save your bacon.

### What products and services does the cloud services team maintain?

> * [ ] [**these**](https://github.com/ucopacme/herd/wiki/org#what-services-does-the-cloud-services-team-provide-to-manage-our-edp-organization)

### What do our core services look like?

![picturethousandwords](images/accounts.png)

### What is a Log archive account?

> * [ ] An account maintained by the cloud services team and dedicated to the
aggregation of logs and meta data from every account in the org. It may be used
as the data source to provide insight to security, operational or product teams.
> * [ ] Cloud services team must provide visibility into logs. How? Dunno. We should test drive a service like [**splunk**]( https://www.splunk.com) or [**datadog**](https://www.datadoghq.com/)
to gain operational and security insight.
> * [ ] We should provide an easy audit feature using our stored archive logs

### What services run in a Log archive account?

> * [ ] global audit trail [**organization cloudtrail**](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
> * [ ] global configuration state [**config aggregator**](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)

TBD other logs from cloudwatch, app, s3, load balancer, waf, etc

### What is a Network Account?

> * [ ] An account maintained by the cloud services team and dedicated to network
support services for accounts in the Org

### What services run in a Network account?

> * [ ] Connect Virtual Private Clouds (VPCs) and on-premises networks to a single [**transit gateway**](https://aws.amazon.com/transit-gateway/)
> * [ ] Dedicated network connection from our data centers to AWS with [**direct connect**](https://aws.amazon.com/directconnect/)
> * [ ] Configure and manage firewall rules across our accounts and applications with [**firewall manager**](https://aws.amazon.com/firewall-manager/)
> * [ ] Central delegated route 53 root level [**hosted zones**](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html)

### What is an Organization Master Account?

> * [ ] An account maintained by the cloud services team and dedicated to the
>   control and governance of all accounts in the org.

### What services run in Organization Master account?

> * [ ] [**master payer**](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
> * [ ] [**billing service**]()

### What is a Security Account?

> * [ ] An account maintained by the cloud services team and dedicated to
>    the security of all accounts in the org.

### What are the Security services?

> * [ ] Continuously monitor for malicious activity and unauthorized behavior to protect our AWS accounts and workloads with [**guard duty**](https://aws.amazon.com/guardduty/)
> * [ ] Analyze, investigate, and quickly identify root causes of potential
  security issues or suspicious activities with [**detective**](https://aws.amazon.com/detective/)
> * [ ] TBD machine learning to automatically discover, classify, and protect sensitive data in AWS [**macie**](https://aws.amazon.com/macie/)
> * [ ] Comprehensive view of our security state in AWS with [**security hub aggregation**](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)

### What is a Shared Services Account?

> * [ ] An account maintained by the cloud services team and dedicated to
providing supporting services for other accounts in the org.

### What services run in a Shared Services account?

> * [ ] securely control access to AWS resources with [**IAM**](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
> * [ ] [**AD**](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html#choosing_an_option)
> * [ ] view and control virtual machines with [**Systems Manager**](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
> * [ ] centrally manage access to multiple AWS accounts and business applications and provide users with single sign-on access to all their assigned accounts and applications from one place with [**SSO**](https://aws.amazon.com/single-sign-on/)
> * [ ] maintain consistent tags with [**tag policies**](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html)
> * [ ] manage and automate tasks on large numbers of resources at one time with [**resource groups**](https://docs.aws.amazon.com/ARG/latest/userguide/welcome.html)
> * [ ] view and manage our quotas from a central location with [**service quotas**](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html)
> * [ ] manage catalogs of IT services approved for use on AWS with [**service catalog**](https://aws.amazon.com/servicecatalog/?aws-service-catalog.sort-by=item.additionalFields.createdDate&aws-service-catalog.sort-order=desc)
> * [ ] share AWS resources within our AWS Organization with [**resource access manager**](https://aws.amazon.com/ram/)

> * [ ] The cloud services team and CCOE will determine the optimal distribution
of core services to provide value to products, product owners and product teams.
**NOTE the distribution and allocation of core services could be split into
more refined accounts, eg maybe IAM/SSO/AD are grouped in one account dedicated
to iam type services while systems manager and resource groups are in another
account as they relate to ec2.

## Will we use AWS Organizations Service to manage our multi-account strategy?

> * [ ] Yes! We have a plan for that [**here**](https://github.com/ucopacme/herd/wiki/org)

### How will we manage IAM in our AWS accounts?

> * [ ] We've got a plan for that [**here**](https://ucop.app.box.com/file/607517971015)

### How and when will we create accounts?

> * [ ] product teams can request 1 development account with a name teamnameDev.
> * [ ] non development accounts are created as needed by the cloud services team in
response to requests for services, eg deploy a test or production version of a
product.
> * [ ] New accounts shall be requested through this
[**form**](https://ucop.service-now.com/nav_to.do?uri=%2Fcom.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3D3c42453713a480503878dbf18144b072%26sysparm_link_parent%3D2ffeb239f0c67400dfe1ca4477ff8a68%26sysparm_catalog%3De0d08b13c3330100c8b837659bba8fb4%26sysparm_catalog_view%3Dcatalog_default).

  Requests for accounts must include

> * [ ] Billing limit exception (defaults:  dev $150/month, build $100/month, test
    $150/month, product $1000/month but less is better!)
> * [ ] Support level exception (defaults:  dev $100/month biz level, build none, test none,
    product none
> * [ ] Account contacts
> * [ ] Team Name


  Requests for Development Team accounts must also include

> * [ ] Environment (dev/build/test) as needed

  Requests for product accounts must also include

> * [ ] Product Name
> * [ ] Product Owner

  Typical types and sequence of events that lead to account requests:

> * [ ] Product team needs an account for development work on their products
> * [ ] Product team needs shared build/test services accounts to create
    pre-production versions of their products
> * [ ] Product team needs an account to host a product

#### How will we name account aliases?

  accounts are generally named after the team or product and environment,
  eg:

  * acmeLogs could be the alias for the account that the acme team uses to host logging function
  * incrediblesDev could be the dev account for the incredibles team
  * killerApp could be the account for the killer app product.

  **NOTE:** we can create alias for accounts but we may want to abstract our account
  names from AWS alias, eg you probably can't create an account with alias
  "logs" and may have to give it a uniq name like acmeLogs.

  Team shared environments are build, dev and test and should have these as postfix.
  Product owners should choose Product and Team names with a preference for brevity.

#### What are the required account contacts?

> * [ ] Root owner - name and email, alias is best
> * [ ] Billing- name and email, alias is best
> * [ ] Operations - name and email, alias is best
> * [ ] Security - name and email, alias is best
> * [ ] Team owner - name and email, alias is best
> * [ ] (For product accounts) Product owner - name and email, alias is best

#### What are the required account contacts for?

> * [ ] TBD, please determine

### Account conventions and services

Accounts come with certain default configurations

#### Certificates

> * [ ] [ACM](https://aws.amazon.com/certificate-manager/) should be used as
needed to create certificates for use with AWS infrastructure (eg load balancers)

#### Wild Card Certificates

> * [ ] wild card ACM certificates for anything.$accountname.$roothostedzone are for
convenience to allow product teams to create non production endpoints without having
to allocate certificates for each application environment prior to production. Product certs
must have a valid cert for $product.fqdn

#### DNS

> * [ ] The cloud services team manages root level hosted zones in a central AWS network account.
> * [ ] The cloud services team will allocate delegated hosted zones of the form $accountname.$roothostedzone.
> * [ ] The central hosted zone is responsible for managing the propagation of NS
records for $accountname.$roothostedzone

#### Tags

  Useful tags should be deployed, cf
  [**tagging strategy**](https://aws.amazon.com/answers/account-management/aws-tagging-strategies/)
  Consider the use of a namespace if you have a tag standard you want, eg
  mytags: so that you can isolate mytags from yourtags.

  Minimum account level tagging requirement:

>  * [ ] Team

 **WARNING: team ownership of accounts is mandatory and non negotiable, we do not support orphaned
  accounts with no team ownership**

####  Billing

> * [ ] Cost containment is a shared responsibility and therefore everyone's concern.
> * [ ] Look at the [**Billing**](https://console.aws.amazon.com/billing/home?#/)
and think about how to reduce cost.
> * [ ] Create a billing alert that notifies
account product owners when they're likely to overspend.
> * [ ] Tags should be in place to evaluate cost per product, team, env, etc.
> * [ ] Set a budget and know what you're spending!

#### CloudTrail

> * [ ] [**Cloudtrail**](https://aws.amazon.com/cloudtrail/) must be enabled in all regions and shipped with checksums to a
 central S3 audit bucket.

#### Security

> * [ ] Security is a shared responsibility and therefore everyone's concern.
Account tenants should consult these services and see what they have to say about the accounts you use.
> * [ ] [**Security Hub**](https://aws.amazon.com/security-hub/) in a core security account.
> * [ ] [**Guard Duty**](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) in a core security account.
> * [ ] [**Detective (preview)**](https://docs.aws.amazon.com/detective/latest/adminguide/what-is-detective.html) in a core security account.


#### Trusted Advisor

> * [ ]   Consult [**Trusted Advisor**](https://console.aws.amazon.com/trustedadvisor/home?#/dashboard).
  This is where you can see service limits. Ops should have a global view of
  service limits and capacity. Devs should know their service limits.
> * [ ]  Trusted Advisor does more at higher support levels. What is the value
>   of trusted advisor at higher support levels?

#### How do we control service level limits

TBD, would like to see self service of service limit with some approval process.

#### Support

> * [ ] Our default support allocation for accounts is TBD. Please determine.
**NOTE:** Support is like voting - use [**Support**](https://aws.amazon.com/premiumsupport/faqs/)
early and often. There is a significant cost to useful support (business level)
so consider the value it brings to an account. Generally dev accounts are the
place where support is most useful. Support can be turned on a la carte in an
emergency provided we have an efficient root access mechanism.  Alternatively
we should consider enterprise support to have a uniform support model. This
should be a data driven decision instead of fud driven decision.

## Lessons Learned
We have used AWS for 3 years as of 12/2019.

### Production endpoints in Shared accounts are no good.
### Imposing our org chart on AWS services is no good.
### We mostly run 3 tier products.
### It's easy to spend stupid money in AWS.
### It's effective but chaotic to grant product teams admin rights in "dev" accounts.
### Products built with pure AWS services are awesome.
### Unmanaged and ungoverned AWS resources are technical debt.
### Naming an account "Prod" or "SuperSecure" does not make it so.
### We need a purpose and plan to use AWS.
### Governance, automation and reusable architecture are critical to our ability to scale and achieve our goals.
### IAM is a pain.
### AWS is complicated.
