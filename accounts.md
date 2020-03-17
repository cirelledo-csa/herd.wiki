# Amazon Web Services Accounts

## Why do we use AWS Accounts?

* to deliver secure, cost effective, efficient, reliable and useful products

## How do we use AWS Accounts to deliver secure, cost effective, efficient, reliable and useful products?

* Through automation using a devsecops shared responsibility model

## What is a product team?

* A product team is a group of people that support a product owned by a product
owner.
* Be nice to them, they can make your bacon.

## Will we have an account [**strategy**](https://docs.aws.amazon.com/whitepapers/latest/cost-optimization-laying-the-foundation/aws-account-structure.html)?

* Yes. As detailed in this document.

## How will our cloud strategy be enforced?

* With automation using something like [**this**](https://github.com/ucopacme/herd/wiki/control-tower)
* Through standard request [**process**](https://ucop.service-now.com/nav_to.do?uri=%2Fcom.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3D3c42453713a480503878dbf18144b072%26sysparm_link_parent%3D2ffeb239f0c67400dfe1ca4477ff8a68%26sysparm_catalog%3De0d08b13c3330100c8b837659bba8fb4%26sysparm_catalog_view%3Dcatalog_default).

## Will our account strategy be consistent with [**Well architected framework**](https://github.com/ucopacme/herd/wiki/architecture)?

* Yes

## Will this document be consistent with our [**Cloud Strategy Document**](https://github.com/ucopacme/herd/wiki/csd)?

* Yes

## Will our cloud strategy be consistent with [**Control Tower**](https://github.com/ucopacme/herd/wiki/csd)?

* Yes by adopting the use of Control Tower [**ASAP**](https://github.com/ucopacme/herd/wiki/control-tower)

## What is the exception process?

*  [**This. Good Luck!**](https://sp.ucop.edu/sites/its/apptech/enterprisearchitecture/Exception/Wiki%20Pages/Home.aspx)

## Why do we need an account strategy document?

* To create ordered, reusable, governed, secure, cost effective, reliable and efficient
deployment of resources that create useful products. The alternative leads to poor hygiene.

## Will we use a single [**AWS Account**](https://aws.amazon.com/account/)?

* No

## Will we use a multi-account strategy?

* Yes

## Why use a multi-account strategy?

* limit complexity for each product team
* provide separation of product teams
* provide easy cost per product team

## Will our account strategy provide applications inventory

* NO, unless applications are placed in separate accounts

## Will our account strategy provide portability of applications?

* NO, unless applications are placed in separate accounts

## Will our account strategy enforce application independence

* NO, unless applications are placed in separate accounts

## Will our account strategy provide ease of application retirement

* NO, unless applications are placed in separate accounts

## What is our multi-account strategy for product teams and their products?

[**development and production**](https://github.com/ucopacme/herd/wiki/accounts-team)

## Will we support recharge?

 Never! Accounts are single payer, we will not support recharge to more than one
payment stream for an account

## What is our multi-account strategy for core services?

Shared core service [**accounts**](https://github.com/ucopacme/herd/wiki/accounts-core)
