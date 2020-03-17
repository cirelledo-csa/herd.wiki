# Product Team Accounts in AWS

## What are the accounts we'll manage for product delivery?

* [x] tl;dr shared Non-Production per team and dedicated Product accounts per product 
* [x] Teams can request shared Non-Production accounts
* [x] Teams can request the promotion of products from shared team accounts to production -
  cloud services team will determine placement of products in accounts.
  Consideration may include separation of cost, economies of scale, security, service requirements,
  etc.

## How do we promote development work to "production" aka product delivery?

Teams create release candidates starting in shared team development accounts and create intermmediate environments that
allow us to promote development efforts to "production".

### Hun?! What does this even look like?!

* [x] tl;dr humans -> code repository <- automation -> resources

More details on [**secure cross account application delivery scheme**](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)
Another variation is this [**enterprise cicd**](https://aws-quickstart.s3.amazonaws.com/quickstart-trek10-serverless-enterprise-cicd/doc/serverless-cicd-for-the-enterprise-on-the-aws-cloud.pdf)

### What is a Non-Production account?

* [x] Production Data can never be hosted in a Non-Production Account.
* [x] A single account shared by a product team used to develop their product(s).
* [x] Product team members have **ADMIN** rights in dev accounts!
* With great power comes great responsibility!
* Pay attention to cost!
* Pay attention to security!
* Clean up after yourself!
* Pay attention to exclamation points!
* Having a hard time cleaning up? infrastructure as code is your friend.
* Not sure about what you're doing? ask for guidance. Ask your peers, Ask AWS.
* generally you should restrict access to your proof of concept efforts to our on prem
network
* Creating security group ingress 0.0.0.0/0? Don't do it!
* Don't know what something means? ask!
* This is a lot of shouting, how do we enforce this?!

### Who manages a Non-Production account?

* [x] Shared responsibility between Cloud services and product teams.

### What services run in a Non-Production account?

* [x] Whatever is needed for Product teams to develop their Products.

### How do we determine the services required to develop a Product?

* [x] Cloud services and product teams work together to determine spec

### What is a Product account?

* [x] Production Data can only be hosted in a Product Account.
* [x] Dedicated account for production endpoints of a product.
* [x] Product and Operations team have limited/read-only role.
* [x] Cross account role allows a build service to deploy and configure resources in
  Product accounts.
* [x] legacy products may require humans with elevated roles to operate
  resources
* [x] net new products should not require humans with elevated roles to operate

### Who creates cross account roles and how?

* [x] Cloud services and product teams work together to determine spec

### Who manages a Product account?

* [x] Cloud services team

### What services run in a Product account?

* [x] Whatever is required of the product

### How do we determine the services required to run a Product?

* [x] Cloud services and product teams work together to determine spec
