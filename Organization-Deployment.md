####  This page describes the process of how the target organization described [here](https://github.com/shselbst/DDoS-IPS/wiki/DDoS%E2%80%90IPS-Wiki-Target-Organization) will be deployed in AWS


## Set Up Virtual Private Cloud (VPC) in [VPC Dashboard](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#Home:)
 - Assign IPv4 CIDR, leaving 16 bits for Host-id as seen below 
![Screenshot (329)](https://github.com/user-attachments/assets/131dbae8-bc6f-4a2a-b35b-798654fd0f0c)

## Set up [VPC Subnets](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#subnets:) 
- Create Subnets "External" and "Internal" with different CIDR blocks (ex. 123.45.1.0/24 & 123.45.2.0/24)
- Create Internal and External [Routing Tables](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#RouteTables:) to assign respectively to the subnets
  - Internal routing table should target local traffic with destination VPC IPv4 CIDR
  - External routing table should have an additional route in which the target is an external [internet gateway](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#igws:) and have all traffic as its destination (0.0.0.0/0) 
    - Create an internet gateway attach it to the VPC, then add its ID as the target for a new route in the external routing table
## Deploy Instances
### Create and deploy a Windows instance using your personal key-pair. This will serve as the admin desktop through which you ssh into other instances
  - Launch this instance in the internal subnet of your VPC
![Screenshot (333)](https://github.com/user-attachments/assets/63095a27-a0ce-4578-84f0-b0e8a42c1497)
  - create a new internal security group that allows
    - rdp only from your local IP
    - all traffic from VPC Subnet External CIDR block

![Screenshot (331)](https://github.com/user-attachments/assets/d3826e41-2e18-4c75-9cc5-7558a442a7ad)
  - right-click on your new windows instance the EC2 Running instances dashboard
    - In the security tab, click on "Get Windows Password" 
    - Upload the personal key-pair you associated it to earlier to decrypt the windows password and save it somewhere secure on your local machine
![Screenshot (332)](https://github.com/user-attachments/assets/1982c292-bb64-49c8-8ed0-8165b4f2732e)

### Create and Deploy redhat [EC2 Instances](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#Home:)
- Note: when SSH-ing into these instances, you will use their private IPs, not their public
- Create a new ".pem" key pair for this organization and save it on your admin windows machine (if you're on a windows OS, simply copy and pasting the file works; otherwise you may try something like [scp](https://www.man7.org/linux/man-pages/man1/scp.1.html)
- In network settings of each instance, change the vpc to the vpc created earlier
  - assign each instance to the external vpc subnet
  - make sure to check the box "Auto-assign public IP"
![Screenshot (340)](https://github.com/user-attachments/assets/fdb07c5d-c1fd-4395-8bb3-40cefad2b082)

#### Sales EC2 Instance 
  - ssh into the instance and install and start necessary dependencies
    - **sudo yum install httpd**
    - **sudo systemctl start httpd**
    - **sudo yum install php**
    - install file editor if not already installed: **sudo yum install nano**
  - create a basic html webpage and php script which creates a webpage in the formats below
  - Link inputs to SQL Tables
  - ~~Add IAM role to allow S3FullAccess so we can interact with our S3 bucket~~
    - ~~Upload SQL table to sale S3 bucket~~
    - Unable to complete the above steps due to limited Vocareum access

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
#### Customer Service EC2 Instance
  - ssh into the instance and install apache2; start apache2
  - create a basic html webpage and php script which creates a webpage in the formats below
  - ##### Creating your MySQL Database
  - in the terminal of the EC2 instance, follow the following steps (copied from Lab 7-1)
    - run command: **yum install php-mysqlnd**
    - run command: **yum install mariadb-server mariadb**
    - run command: **systemctl start mariadb**
    - run command: **systemctl enable mariadb.service**
    - run command: **mysql_secure_installation**
    - When asked for root password, set one and remember it for later. Recall your username is "root"
    - Log in to your MySQL Server: **mysql -u root -p** and enter your password
    - Create a new database: **mysql> CREATE DATABASE name;**
    - Switch current database to the one you just made: **USE name**
    - Create help_ticket table within that database: **CREATE TABLE help_tickets (email VARCHAR(255), issue TEXT);**
    - Grant access to another user to integrate into your php: **GRANT ALL PRIVILEGES ON name.\* To 'user'@'localhost' IDENTIFIED BY 'password';** Please change these to more secure, unguessable credentials
      - Whatever credentials you add here should be used in your script
```
Hello! If you are experiencing technical difficulties, have questions about a product, or have any other related troubles or complaints, please call this number 123-456-7890 or submit a help ticket below:

Help ticket:
Email address: [____]
Describe the issue here [____]
[Submit]
```
## Create and connect an external security group for the EC2 Instances
- Allow ssh from internal subnet CIDR
- Allow HTTP and HTTPS from all IPs
## Create [S3 Buckets](https://us-east-1.console.aws.amazon.com/s3/buckets?region=us-east-1&region=us-east-1)
### Marketing
#### This bucket contains information which is already public, so we will be allowing public read access in order to display images
  - Create Bucket
  - Enable ACLs
    - Keep "Bucket owner preferred" ![Screenshot (338)](https://github.com/user-attachments/assets/be05ae37-4013-4aca-a151-b6fd5791347b)
  - In the "Block Public Access" Settings, check only "Block public access to buckets and objects granted through new access control lists (ACLs)" and "Block public access to buckets and objects granted through new public bucket or access point policies"
![Screenshot (337)](https://github.com/user-attachments/assets/fb8ebbc8-4a89-46e6-9f52-13fe557bc720)
  - Utilize Server-side encryption with Amazon S3 managed Keys
  - Enable Bucket Versioning
  - Add in promotional materials
    - When adding to this bucket, make sure to check "Grant public-read access" in the ACL section 
![Screenshot (339)](https://github.com/user-attachments/assets/1143fc5d-8516-4606-ad38-95c3f0227b5c)
    - **EDIT PHP SCRIPT IN SALES TO CONTAIN THESE URLS**
      - [Image1](https://55-org-marketing1.s3.amazonaws.com/telescope1.jpeg)
      - [Image2](https://55-org-marketing1.s3.amazonaws.com/telescope2.jpeg)
      - [Image3](https://55-org-marketing1.s3.amazonaws.com/telescope3.jpeg)
### HR and Management
  - Create Bucket
  - Block all public access
  - Utilize Server-side encryption with Amazon S3 managed Keys
  - Enable Bucket Versioning
  - Add in employee documents and sql table with information
  - Save EC2 ssh keys here
## Set up sales inventory and records
  - Create a new redhat EC2 Instance
    - use the key-pair login from the above EC2 instances
    - in network settings
      - associate with the organization's VPC and its internal subnet
      - enable public IP
      - Use your internal security group
<img width="451" alt="image" src="https://github.com/user-attachments/assets/d88bd5b5-021f-4a0d-a730-54001cbd9c07">
  - Utilize Server-side encryption with Amazon S3 managed Keys
  - Enable Bucket Versioning
 - in the terminal of the EC2 instance, follow the following steps (copied from Lab 7-1)
      - run command: **yum install php-mysqlnd**
      - run command: **yum install mariadb-server mariadb**
      - run command: **systemctl start mariadb**
      - run command: **systemctl enable mariadb.service**
      - run command: **mysql_secure_installation**
      - When asked for root password, set one and remember it for later. Recall your username is "root"
      - Log in to your MySQL Server: **mysql -u root -p** and enter your password
      - Create a new database: **mysql> CREATE DATABASE name;**
      - Switch current database to the one you just made: **USE name**
      - Create sales database: **CREATE TABLE sales (product VARCHAR(255) NOT NULL, quantity INT NOT NULL);**
      - Create inventory database: **CREATE TABLE inventory ( product VARCHAR(255) NOT NULL, quantity INT NOT NULL );**
        - add relevant information to inventory ex. "INSERT INTO inventory (product, quantity) VALUES ('Telescope1', 100);"
      - Grant access to another user to integrate into your php: **GRANT ALL PRIVILEGES ON name.\* To 'user'@'localhost' IDENTIFIED BY 'password';** Please change these to more secure, unguessable credentials
      - Whatever credentials you add here should be used in [this] script **FIX TO LINK TO ACTUAL PROCESS_ORDER.PHP**
Identity-based policy in Vocareum disallows creation of RDS and IAM use, so we are unable to perform this step 
~~## Set up [Amazon RDS](https://us-east-1.console.aws.amazon.com/rds/home?region=us-east-1#)~~

~~- Sales~~

  ~~- Create MariaDB database~~

  ~~- Add information of previous sales~~

  ~~- Write stored procedure to subtract from inventory whenever a new sale is made~~

  ~~- Write a trigger to call stored procedure when sales database is updated~~

~~- Inventory~~

  ~~- Create MariaDB database~~

  ~~- Add information of current inventory~~

~~- Change access control permissions so that Sales and Inventory RDSs can access each other~~








