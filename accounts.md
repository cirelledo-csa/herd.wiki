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

* [x] Never! Accounts are single payer, we will not support recharge to more than one
payment stream for an account

## What is our multi-account strategy for core services?

Shared core service [**accounts**](https://github.com/ucopacme/herd/wiki/production#what-is-a-product-account)
