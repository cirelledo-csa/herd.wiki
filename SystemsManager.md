# [Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)

Install [Systems Manager (ssm) agent](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-managedinstances.html)
on all (vm/ec2) OS we manage.

Consult [best practices](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-best-practices.html)

## howto:

### install:

ssm agent comes pre-installed on [amazon linux](https://aws.amazon.com/amazon-linux-2/) and modern [windows 2016/2019](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-install-ssm-win.html)

Here's a way to install Systems Manager on legacy linux systems:

[ansible role](https://github.com/ucopacme/ansible-aws-ssm/tree/master/ucopacme.aws-ssm-agent)

### list online instances:

```
 aws ssm describe-instance-information  --output json | jq -r '.InstanceInformationList[]  | select (.PingStatus=="Online") | [.InstanceId,.ComputerName] | @tsv'
```

### list Windows instances:

```
aws ssm describe-instance-information  --output json | jq -r '.InstanceInformationList[] | select (.PlatformType=="Windows") '
```

### run a command:

```
 cid=$(aws ssm send-command --instance-ids "$iid" --document-name "AWS-RunShellScript" --comment "ssm runs as who?" --parameters commands=whoami --output json | jq -r .Command.CommandId)
```

### get output of a ssm command:

```
aws ssm list-command-invocations --command-id $cid --details --output json | jq -r  .CommandInvocations[].CommandPlugins[].Output
root
```

**Notice that ssm runs as root! with great power comes great responsibility**

### gather software inventory 1x/day:

```
 aws ssm create-association --name AWS-GatherSoftwareInventory --targets Key=InstanceIds,Values=* --schedule-expression "rate(1 day)" --parameters applications=Enabled,awsComponents=Enabled,customInventory=Enabled,instanceDetailedInformation=Enabled,networkConfig=Enabled,services=Enabled,windowsRoles=Enabled,windowsUpdates=Enabled
```

### update ssm 1x/week:

```
 aws ssm create-association --targets Key=InstanceIds,Values=* --name AWS-UpdateSSMAgent --schedule-expression "cron(0 0 2 ? * SUN *)"
```

### query inventory  for application names and versions

```
 aws ssm get-inventory --aggregators "Expression=AWS:Application.Name"aws ssm get-inventory --aggregators '[{"Expression": "AWS:Application.Name", "Aggregators":[{"Expression": "AWS:Application.Version"}]}]'|jq -r '.Entities[].Data' |jq -r '.["AWS:Application"].Content[] | [.Name,.Version,.Count] | @csv'
```
