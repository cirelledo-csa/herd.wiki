Our ask of the cloud committee members is that you work together as a team to 
validate and improve this document so that we can move it from draft to a
proposal. First read this document start to finish for context. Then go back
and find the checked items that look like:

> * [ ] let's do this 

and modify to one of the these:

> * [x] let's do this

> * [x] let's do it better this way 

> * [x] ~~let's do this~~


# Product delivery in AWS

> * [ ] tl;dr humans -> git <- pipeline -> resources

**Note** we use codecommit as an example of an easy to use and secure git service. It could be some other git service like github.

The picture below delivers a product that runs as a lambda function, but it
could be any collection of AWS services, eg 3 tiered product using application
load balancer, container based middleware and rds backend data base.

![cross account deployment scheme](https://d2908q01vomqb2.cloudfront.net/7719a1c782a1ba91c031a682a0a2f8658209adbf/2017/05/08/CrossAccount-CI-CD.jpg)

More details on [**secure cross account application delivery scheme**](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)
Another variation is this [**enterprise cicd**](https://aws-quickstart.s3.amazonaws.com/quickstart-trek10-serverless-enterprise-cicd/doc/serverless-cicd-for-the-enterprise-on-the-aws-cloud.pdf)

## What are the accounts we'll manage for product delivery?

> * [ ] TL;DR shared dev, build, test in support of dedicated Product accounts

### What is a Dev account?

> * [ ] A single account shared by a product team used to develop their product(s).
> * [ ] Product team has admin rights in dev accounts.
> * [ ] With great power comes great responsibility!
> * [ ] Pay attention to cost!
> * [ ] Pay attention to security!
> * [ ] Clean up after yourself!
> * [ ] Pay attention to exclamation points!
> * [ ] Having a hard time cleaning up? infrastructure as code is your friend.
> * [ ] Not sure about what you're doing? ask for guidance. Ask your peers, Ask
    AWS.
> * [ ] generally you should restrict access to your proof of concept efforts to our on prem
    network
> * [ ] Creating security group ingress 0.0.0.0/0? Don't do it!
> * [ ] Don't know what something means? ask!
> * [ ] Do we really need dev per team? Can we have single dev account shared by all teams and products?
> * [ ] Do we really need dev accounts? Can teams BYO/DIY dev?
> * [ ] A team usually starts with a dev account and adds build/test/$product as needed.

### What services run in a Dev account?

> * [ ] Whatever is needed for Product teams to develop their Products.

### How do we determine the services required to develop a Product?

> * [ ] Cloud services and product team work together to determine spec

### What is a Build account?

> * [ ] build accounts host a product team's shared services to support deployment of their products
to pre-production and production environments. Services that could run in build are:
> * [ ] Devs have limited/read-only role in build accounts. Ops have admin role.
> * [ ] Do we really need build per team? Can we have single build account shared by all teams and products?
> * [ ] Do we really need build? Can we use something else to deploy product endpoints?

### How do we determine the services required to build a Product?

> * [ ] Cloud services and product team work together to determine spec

### What services run in a Build account?

> * [ ] [**codepipeline**](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
> * [ ] [**codebuild**](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
> * [ ] [**elastic container registry (ecr)**](https://aws.amazon.com/ecr/)
> * [ ] [**cloudwatch logging**](https://www.amazonaws.cn/en/cloudwatch/)

### What is a Test account?

> * [ ] A shared account that hosts all pre-production endpoints of a product team's product.
> * [ ] Product and Operations team have limited/read-only role.
> * [ ] Cross account role allows a build account to deploy and configure
  pre-production resources in test.
> * [ ] Do we really need test per product team? Can we have a shared test for all teams and and products ?
> * [ ] Do we really need test? Can we use dev to run non prod?

### What services run in a Test account?

> * [ ] Whatever is required to test a product

### How do we determine the services required to test a Product?

> * [ ] Cloud services and product team work together to determine spec

### What is a Product account?

> * [ ] Dedicated account for production endpoints of a product.
> * [ ]  Product and Ops team have limited/read-only role.
> * [ ]  Cross account role allows a build account to deploy and configure resources in
  Product accounts.
> * [ ] Who creates cross account roles and how?
> * [ ] Do we really need product accounts? Can we run all products in a shared account?

### What services run in a Product account?

> * [ ] Whatever is required of the product

### How do we determine the services required to run a Product?

> * [ ] Cloud services and product team work together to determine spec

### Fictional sample ccm work:

home work assignment:

#### What is a Developer Sandbox Account?

> * [ ] An account dedicated to a single human granted admin with a default $200
>   budget and 3 month life span. Account will be automatically terminated when
>   budget or life span is exceeded.

sample responses:

#### What is a Developer Sandbox Account?

> * [x] **Not doing this!** ~~An account dedicated to a single human granted admin with a default $200
>   budget and 3 month life span. Account will be automatically terminated when
>   budget or life span is exceeded.~~
> * **NOTE:** Maybe not initially but could be useful. EG work with a contractor
on short lived project, make a developer sandbox in the test org and discard at
completion of project. Let's hibernate this idea and revisit in 2021.

#### What is a Developer Sandbox Account?

> * [x] Awesome idea! An account dedicated to a single human granted admin with
an **unlimited budget** and **infinite life span**.
> * **NOTE:** just seeing if you're paying attention
