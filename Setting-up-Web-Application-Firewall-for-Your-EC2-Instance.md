### This page walks us through how to set up a Web Application Firewall tied to our external EC2 instance.

We utilize [this](https://www.youtube.com/watch?v=FHRXXrQ765M) tutorial, starting around 10:50 at the start of the "Implementing Load Balancer Section," however in order to use the load balancer we have to set up an additional subnet in another region. We also have to set up a target group.

#### Setting up a Stand-in Regional Subnet
1. Create a new Subnet [here](https://us-east-1.console.aws.amazon.com/vpcconsole/home?region=us-east-1#subnets:) 
2. Attach the subnet to your VPC 
3. Give your Subnet a name that signifies it is purely a stand-in that allows us to use the load-balancer.
4. **Attach the subnet to a region that was not included in your external subnet's region**
5. Choose an IPv4 CIDR block that has not been used yet
![Screenshot (6)](https://github.com/user-attachments/assets/328a0400-c603-4e9b-892f-83e669a94446)
6. Now Attach that subnet to the external routing table

#### Setting Up Your Target Group
1. Create a new target group [here](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#TargetGroups:)
2. Choose Target Type "Instances"
3. Select your VPC
4. Leave all other settings default, and create the target group
5. Associate the target group with your **external** EC2 instance 
6. Click "Add as Pending Below"
![Screenshot (8)](https://github.com/user-attachments/assets/f3a29ac3-03b3-4965-b877-a82847beafc6)
7. Create Target Group

#### Creating the Load Balancer
1. Create a new Load Balancer [here](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#LoadBalancers:)
2. Make sure to create an "Application Load Balancer"
3. Give your Load Balancer a name and leave the "Basic Configuration" Settings default otherwise 
4. In the "Network Mapping" Section, select your VPC and **both** availability zones below. One of which will associate to your stand-in subnet
![Screenshot (7)](https://github.com/user-attachments/assets/832b1423-12f3-41fc-8174-d8f114188b0b)
5. Select your external security group
6. In "Listeners and Routing" select the target group we created earlier
![Screenshot (9)](https://github.com/user-attachments/assets/bcf06e67-8e0c-44fd-b0ec-2bd661c7c454)
7. Create the Load Balancer

#### Setting Up WAF
1. Navigate [here](https://us-east-1.console.aws.amazon.com/wafv2/homev2/start?region=us-east-1) to create your WAF
2. Select "Regional Resources" at the top and name your WAF
3. At the bottom, click "Add AWS Resource" 
4. Select "Application Load Balancer"
5. Add the Load Balancer we just created
6. For now, just click "Next" until you get to the final screen and create your ACL. Currently this ACL does nothing, but we can change this as we go through our solutions. 

