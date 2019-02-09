
# THIS IS A DRAFT!

# Amazon Web Services Accounts and Roles

## We allocate accounts to fit into a [secure cross account application delivery scheme](https://aws.amazon.com/blogs/devops/aws-building-a-secure-cross-account-continuous-delivery-pipeline/)

### Account types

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
