### Region - Availability Zones

### IAM Overview

```
Identity and Access Management

Principle - is a person or an application that can make a request for an action or operation on an AWS resource

Identity based policy, Resource Based policy
```

### Create IAM user and Group
#### Administrator Access
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*"
        }
    ]
}
Means all actions on all resources are allowed
```

### VPC - Virtual Private Cloud

```
you can create a VPC inside a Region
Inside VPC there can be public subnets and private subnets

Some service has only public ip address/endpoints ex) DynamoDB, s3
```

### create a custom VPC

```
every region will have a default VPC
```

![Firewall](https://github.com/ponskillhub/AWSFundamentals/blob/main/img/statefullfirewall.png)


### NACL

```
NACLs are involved when one subnet communicates to another subnet
NACLs are stateless firewalls
```

![securitygroups](https://github.com/ponskillhub/AWSFundamentals/blob/main/img/securitygroups1.png)

### Security groups
```
Security groups are stateful firewalls.
```

![](https://github.com/ponskillhub/AWSFundamentals/blob/main/img/securitygroups2.png)

### Security groups vs NCLs

![](https://github.com/ponskillhub/AWSFundamentals/blob/main/img/securitygroupsVSNCLS.png)

### AWS cli - configure

```
root@e786c7954cce:/# aws configure
AWS Access Key ID [None]: AKIA6KQJWQPQQIRKZXYE
AWS Secret Access Key [None]: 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
Default region name [None]: us-east-1
Default output format [None]:
```