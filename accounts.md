
# THIS IS A DRAFT!

# Amazon Web Services Accounts



  

## [Secure cross account application delivery](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)

### Account types

#### Dev

  Devs and Ops have full control over this account.

    * with great power comes great responsibility

    * if you're not sure about what you're doing ask for guidance

    * generally you should restrict access to your poc efforts to our on prem
    network

      * Creating security group ingress 0.0.0.0/0? Don't do it!

      * don't know what that means? ask!

#### Tools

  Devs have limited/read-only access in this account. Ops has full control.

#### Test/Prod

  Dev and Ops team have limited/read-only access
