# The goal of this project is to deploy a security solution for a cloud-based organization. 
#### See [here](https://github.com/shselbst/DDoS-IPS/wiki/DDoS%E2%80%90IPS-Wiki-Target-Organization) for more information on the organization's structure.

This solution focuses primarily on the prevention of Distributed Denial of Service attacks and common web application exploits. 

# Issues & Solutions
Here we establish current vulnerabilities of the organization.

### SQL Injection 
SQL injection occurs when an attacker submits malicious SQL queries into a user-interactable text-field tied to an SQL table. This can be used to add, see, change, or delete items in the connected table and so is important to prevent. 

On the customer service page of the organization, the user may submit their email and list an issue they've been having. 
![Screenshot (4)](https://github.com/user-attachments/assets/d74d97a1-05a1-40b5-aa5e-285228231c96)
We can use SQL injection to alter the values of previous tickets. See the original php code below.
```php
$conn->query("INSERT INTO help_tickets (email, issue) VALUES ('$email', '$issue')");
```
Say when we process the 'issue' part of the submission, we limit it to 200 characters, and we do this to manage how much space ..... **COME BACK TO**

#### Solution

### Botnet Attack
A botnet attack is a type of Distributed Denial of Service attack in which an attacker recruits a network of "zombies," or systems that the attacker has gained control of in such a way that they may coordinate those systems to generate an inordinate amount of traffic to a web server. The botnet devices will often continue to operate as normal for month until they are "awakened" and begin sending high rates of requests to a singular web server or a group of webservers owned by the target. This overwhelms the web server, either causing it to crash or taking up so much space that those who are not in the botnet (actual users) can no longer access the site. This could also be used to submit an overwhelming amount of fake help tickets or sales, drowning out our actual users and rendering our data useless.

#### Solution  
The goal of this solution is going to be to make sure that anyone who visits our site is an actual user and to prevent unwanted traffic. We will do this by setting up a Captcha System through AWS WAF which will require all users pass through a Captcha before actually getting to our website. Thus, connections without a human entity behind them will fail to reach our site and input poor data or overwhelm it. 

1. We first set up our Web Application Firewall Access Control List as shown [here](https://github.com/shselbst/DDoS-IPS/wiki/Setting-up-Web-Application-Firewall-for-Your-EC2-Instance) 
2. Navigate to the Rules tab of your Web ACL
3. Click Add rule and create your own rule 
![Screenshot (15)](https://github.com/user-attachments/assets/5c2fb9cb-3d94-4b34-aec6-78f0fe0327b8)
4. Name your Rule something like "CAPTCHA_ALL" 
5. Change "If a request..." to (OR)
![Screenshot (16)](https://github.com/user-attachments/assets/4872d7f0-5cf5-405c-8eb5-610e90283530)
6. Add in the following configuration in order to capture all traffic:
![Screenshot (13)](https://github.com/user-attachments/assets/57497a90-c6eb-4bb9-980e-7980924aa58d)
7. In the action section, select CAPTCHA.
8. Select "Custom Immunity Time for This Rule" and lower it as much as it will go. For me, that was 60 seconds. 
![Screenshot (14)](https://github.com/user-attachments/assets/81693024-6373-4fa7-a55b-f9a41a4dd502)
9. Create the Rule
10. If we try to visit the website through the load balancer's DNS name now, we will have to pass a CAPTCHA to use the website.
![Screenshot (17)](https://github.com/user-attachments/assets/c5546e7e-d34e-4552-9dc6-25abea53e23f)

### DOS from singular IP
Denial of Service from a single IP address
#### Solution

### Spoofing Attack
#### Amplification Attack
#### Solution for Spoofing & Amplification

### XSS
#### Reflected XSS
##### Solution
#### Stored XSS
##### Solution

### Breach of Confidentiality of Financial Info
#### Breach at Rest
##### Solution
#### Breach in Transit 
##### Solution