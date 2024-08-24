# The goal of this project is to deploy a security solution for a cloud-based organization. 
#### See [here](https://github.com/shselbst/DDoS-IPS/wiki/DDoS%E2%80%90IPS-Wiki-Target-Organization) for more information on the organization's structure.

This solution focuses primarily on the prevention of Distributed Denial of Service attacks and common web application exploits. 

# Issues
Here we establish current vulnerabilities of the organization.

### SQL Injection 
SQL injection occurs when an attacker submits malicious SQL queries into a user-interactable text-field tied to an SQL table. This can be used to add, see, change, or delete items in the connected table and so is important to prevent. 

On the customer service page of the organization, the user may submit their email and list an issue they've been having. 
![Screenshot (4)](https://github.com/user-attachments/assets/d74d97a1-05a1-40b5-aa5e-285228231c96)
We can use SQL injection to alter the values of previous tickets. See the original php code below.
```php
$conn->query("INSERT INTO help_tickets (email, issue) VALUES ('$email', '$issue')");
```


### Botnet Attack

### DOS from singular IP

### XSS

### Breach of Confidentiality of Financial Info