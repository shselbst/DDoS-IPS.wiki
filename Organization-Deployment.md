####  This page describes the process of how the target organization described [here](https://github.com/shselbst/DDoS-IPS/wiki/DDoS%E2%80%90IPS-Wiki-Target-Organization) will be deployed in AWS

# how are we taking care of ssh keys?
# there is now a new s3 bucket in sales

1. Set Up Virtual Private Cloud (VPC) in [VPC Dashboard](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#Home:)
 - Assign IPv4 CIDR, leaving 16 bits for Host-id (ex. 123.45.0.0/16) 
2. Set up [VPC Subnets](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#subnets:) 
- Create Subnets "External" and "Internal" with different CIDR blocks (ex. 123.45.1.0/24 & 123.45.2.0/24)
- Create Internal and External [Routing Tables](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#RouteTables:) to assign respectively to the subnets
  - Internal routing table should target local traffic with destination VPC IPv4 CIDR
  - External routing table should target the external [internet gateway](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#igws:) and have all traffic as its destination (0.0.0.0/0) 
    - Create an internet gateway and attach it to the VPC, then add its ID as the target for the external routing table
3. Create and Deploy [EC2 Instances](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#Home:)
- Sales EC2 Instance 
  - ssh into the instance and install apache2; start apache2
  - create a basic html webpage and php script which creates a webpage in the formats below
  - Link inputs to SQL Tables
  - Upload SQL table to sale S3 bucket

``` 
Welcome to StoreName! See our wonderful products!

Product1
Image of Product1

Product2 
Image of Product2

...

Which product would you like? [______]
How many would you like? [______]
[Submit]
```
- Clicking submit should lead you to a page formatted like the following
```
Congrats on purchasing ProductN!
Image of ProductN

Enter shipping address [______]
Enter Credit Card Number [______]
Enter Card Expiration Date [_______]
Enter Card Security Numbers [______]
Enter billing address [_______]
[Submit]
```





