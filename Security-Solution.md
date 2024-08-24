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
A botnet attack is a type of Distributed Denial of Service attack in which an attacker recruits a network of "zombies," or systems that the attacker has gained control of in such a way that they may coordinate those systems to generate an inordinate amount of traffic to a web server. The botnet devices will often continue to operate as normal for month until they are "awakened" and begin sending high rates of requests to a singular web server or a group of webservers owned by the target. This overwhelms the web server, either causing it to crash or taking up so much space that those who are not in the botnet (actual users) can no longer access the site. 

#### Solution  
The goal of this solution is going to be to make sure that anyone who visits our site is an actual user, 

First, we set up our Web Application Firewall Access Control List as shown [here](https://github.com/shselbst/DDoS-IPS/wiki/Setting-up-Web-Application-Firewall-for-Your-EC2-Instance) 

### DOS from singular IP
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