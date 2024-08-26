# The goal of this project is to deploy a security solution for a cloud-based organization. 
#### See [here](https://github.com/shselbst/DDoS-IPS/wiki/DDoS%E2%80%90IPS-Wiki-Target-Organization) for more information on the organization's structure.

This solution focuses primarily on the prevention of Distributed Denial of Service attacks and common web application exploits. 

# Issues & Solutions
Here we establish current vulnerabilities of the organization and how this solution addresses them.

### SQL Injection 
SQL injection occurs when an attacker submits malicious SQL queries into a user-interactable text-field tied to an SQL table. This can be used to add, see, change, or delete items in the connected table and so is important to prevent. 

On the sales page of the organization, the user submits their financial information, and on the next page, they are told the package will be shipped to their address.
![Screenshot (32)](https://github.com/user-attachments/assets/8c2e59e1-59d5-4a5d-bc88-0941679e96e3)
![Screenshot (33)](https://github.com/user-attachments/assets/86df8ba1-4576-4124-bf64-a140daeefe15)

In order to get our address in a way that makes sure the order was successful, the php behind the make_order page contains the following code:
```php
// check if everything was put in the table correctly (will tell them their address if so)
    $sql2 =  "SELECT shipping_address FROM orders WHERE cc_number = '$cc_number'";
    $response = $conn->query($sql2);
    if ($response->num_rows > 0) { // if tje tab;e isnt empty
         $row = $response->fetch_assoc(); // grab the first row
         $this_shipping_address = "the given address ". $row['shipping_address'];
     } else {
        $this_shipping_address = "ORDER UNSUCCESSFUL";
     }
```
We can use SQL injection to see the value of another user's address by focusing on the SQL query above
```SQL
$sql2 =  "SELECT shipping_address FROM orders WHERE cc_number = '$cc_number'";
```
If we instead of putting our actual credit card number in the table, put part of an SQL query, we can alter our output. 
```
sumnum' OR '2'='2
```
![Screenshot (34)](https://github.com/user-attachments/assets/32d7234d-c63b-46f4-bb12-ef8584ddca61)
which turns our original query into the following when our variable $cc_number is evaluated: 
```SQL
$sql2 =  "SELECT shipping_address FROM orders WHERE cc_number = 'sumnum' OR '2'='2'";
```
This retrieves *all* records of shipping addresses from the table but since the php only grabs whatever is in the first row of the table, we will see the first address entered which was:
![Screenshot (35)](https://github.com/user-attachments/assets/d9ec88cc-2ffa-4b02-a973-1c7b86747bcb)

This is obviously dangerous as anyone could then see your address if you ordered from the website.

#### Solution
There are two solutions to this issue, but only one can be counted as a post-production solution.

The first and obvious solution is to use prepared statements. What these do is prevent the injected SQL to just be tacked on at the end of the query and instead add it later as a variable value, meaning our credit card number would have been registered as "sumnum' OR '2'='2" without changing the query. 
There is no easy way within the scope of this project to create a solution which converts bare SQL queries into prepared statements, so we will focus on using AWS WAF which can help defend our system even without prepared statements (but you should add them still for defense in depth). I encourage you to look into [prepared statements](https://dev.mysql.com/doc/refman/8.4/en/sql-prepared-statements.html) for future coding endeavors. 

[AWS WAF Rule for SQL Injection](https://www.youtube.com/watch?v=dgRrW3X35Hk): 
1. We first set up our Web Application Firewall Access Control List as shown [here](https://github.com/shselbst/DDoS-IPS/wiki/Setting-up-Web-Application-Firewall-for-Your-EC2-Instance) 
2. Navigate to the Rules tab of your Web ACL
3. Click Add rule and click "Add managed rule group"
![Screenshot (36)](https://github.com/user-attachments/assets/322b4957-17c4-4fbd-ba5d-1121d5c94e10)
4. Select the drop down "AWS managed rule groups"
5. Scroll down until you see "SQL Database" and select "Add to web ACL" and "Edit"
![Screenshot (37)](https://github.com/user-attachments/assets/ae24278b-4a8b-4821-bd68-96da56b67213)
6. In "SQL Database Rules", override all rule actions to "Override to Block"
![Screenshot (38)](https://github.com/user-attachments/assets/8845e1b4-5d6a-43c4-8338-737ee5c704e4)
7. Leave all other settings default, click "Save Rule", and then "Add Rules"

Now let us try the SQL injection attack again. 
![Screenshot (39)](https://github.com/user-attachments/assets/96e5233f-5adf-49ce-b238-6c48d5987efe)
Instead of seeing an address on the next page, we now get 
![Screenshot (40)](https://github.com/user-attachments/assets/9790d31c-2586-4f1e-ac2d-10f11d2b3465)
This is because the AWS WAF detected our SQL injection attempt and prevented the malicious request from ever reaching our web server. Thus, the solution works.

### Botnet Attack
A botnet attack is a type of Distributed Denial of Service attack in which an attacker recruits a network of "zombies," or systems that the attacker has gained control of in such a way that they may coordinate those systems to generate an inordinate amount of traffic to a web server. The botnet devices will often continue to operate as normal for month until they are "awakened" and begin sending high rates of requests to a singular web server or a group of webservers owned by the target. This overwhelms the web server, either causing it to crash or taking up so much space that those who are not in the botnet (actual users) can no longer access the site. This could also be used to submit an overwhelming amount of fake help tickets or sales, drowning out our actual users and rendering our data useless. When we are overwhelmed by an amount of requests, that is called [resource exhaustion](https://docs.google.com/presentation/d/1ZrCdqAZtqnohtQdpQ-lpZy753lCltf2LOXTIXIOLQ_E/edit#slide=id.g2eb54699701_0_10).

#### Solution  
The goal of this solution is going to be to make sure that anyone who visits our site is an actual user and to prevent unwanted traffic. We will do this by setting up a Captcha System through AWS WAF which will require all users pass through a Captcha before actually getting to our website. Thus, connections without a human entity behind them will fail to reach our site and input poor data or overwhelm it. W

1. Go to the Web ACL you created earlier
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

### [Spoofing Attack](https://www.cloudflare.com/learning/ddos/glossary/ip-spoofing/)
Spoofing attacks are a type of Denial of Service attack in which an attacker sends web packets to a server, but instead of putting their IP address into the packet source information, they put a victim's IP address. The attacker sends a ton of web packets to the server, which when they are responded to get sent to the victim's IP, overloading their system and either causing it to crash or prevent it from receiving other requests.

#### Amplification Attack
An amplification attack is a type of spoofing attack that refers to a specific type of request-response relationship. Here we are looking at a small request which generates a large answer. This could be something as simple as requesting a massive file located in the server and sending thousands of responses to the victim's IP containing this huge amount of information. This will quickly overwhelm the victim and use up all of their bandwidth, known as [bandwidth exhaustion](https://docs.google.com/presentation/d/1ZrCdqAZtqnohtQdpQ-lpZy753lCltf2LOXTIXIOLQ_E/edit#slide=id.g2eb54699701_0_10).


#### Solution for Spoofing & Amplification
In the case of Spoofing and Amplification attacks, the malicious responses are typically coming from one or just a handful of servers. We cannot prevent the malicious requests to some other server from being made, but we can limit the responses we receive -- or at least how quickly we receive them. By limiting the amount or frequency of packets sent to our web server, we can spread out the huge amounts of data we receive into a manageable time frame. 

Let us examine the behavior of our website before implementing our solution. 
You may have to disable the earlier CAPTCHA rule by temporarily changing it's action from 'block' to 'count'.

We will be using the ["loadtest"](https://www.youtube.com/watch?v=giom15lKzJ8) tool to simulate a DoS attack like Spoofing and Amplification. 
1. In the termminal of an ec2 instance, download npm **sudo yum install npm**
2. Install loadtest **sudo npm install -g loadtest**
3. execute the following, replacing DNS_NAME with the DNS name of your load balancer **loadtest -n 9000 -c 1 --rps 200 http://DNS_NAME**

This command sends 9000 requests one time at a rate of 200 requests per second and gives a report of responses to those requests as well as latency. 
Executing the above command should give us an output like this:
![Screenshot (20)](https://github.com/user-attachments/assets/4670c12b-dd67-4c47-9588-38a3f44dc7a0)
Observe that there are 0 Errors, meaning that all requests were successful connections

We will make use of AWS WAF created in the previous section to introduce a [rate-limiting](https://developers.cloudflare.com/learning-paths/application-security/rate-limiting/features/) rule.
1. Navigate to the Rules tab of your Web ACL
2. Click Add rule and create your own rule 
![Screenshot (15)](https://github.com/user-attachments/assets/5c2fb9cb-3d94-4b34-aec6-78f0fe0327b8)
3. Name rule something like "rate_limit_all"
4. Select "Rate-based rule"
5. Set your rate limit to 200 and your evaluation window to 2 minutes. 
6. Keep all other settings at default. 
![Screenshot (21)](https://github.com/user-attachments/assets/a1d8c8a9-ac25-4def-805a-332c9a545c0f)

Now execute the same loadtest command from before and observe the output:
![Screenshot (23)](https://github.com/user-attachments/assets/5c206574-28be-4fa0-9889-34f732de9025)

A majority of requests are now blocked, so our rate-limiting tool is successful.


### [XSS](https://docs.google.com/presentation/d/1awG3jlmGXnlFzdvuZ_F1Wnpfr5xFRzs7bIF-HGEICF4/edit#slide=id.g2f0e52b97e6_0_458)
Cross-site scripting is a type of web application exploit in which an attacker injects malicious code into an otherwise trustworthy website, typically so that it executes on another user's machine. Any part of a web server with user-input that is not validated or normalized is at risk to these attacks.
There are two types of XSS or cross-site scripting: reflected and stored. Reflected XSS executes and appears immediately after it is submitted. This could be as simple as an alert appearing on the user's screen or redirecting them to a malicious site. For the purposes of this project, we will use reflected XSS on our self rather than a different end user. Stored XSS is javascript stored in a database such that it executes when that item is retrieved from the database. 


#### XSS Solution Installation
For the purposes of creating a solution for XSS, we will be using a bash script executed in the terminal to alter .php files. It surrounds all user-inputs which are not correctly normalized with **htmlspecialchars** which will prevent scripts from being stored in a way understandable to html.
I struggled to generalize this script to get more than just $_POST calls, but it eventually got there after a couple hours of consistent fiddling.

1. In your EC2 instance on which your web server is hosted, cd into **/var/www/html**
2. Run **sudo touch xss_sol.sh**
3. Now alter that file to contain the bash script located [here](https://github.com/shselbst/DDoS-IPS/blob/main/xss_sol.sh)
4. Run **sudo chmod +x xss_sol.sh** to allow the file to execute
5. For each .php file you want to correctly validate, run the following command **sudo ./xss_sol.sh input_file.php output_file.php** where the input file is the php you are normalizing and the output file is the file which will contained the normalized version. These can be the same file if you would like.

Example: 
Say we have the following file, an unprotected early version of submit_ticket.php:
```
<!DOCTYPE html>
<html>
<head>
</head>
<body>
    <h1>Thank You!</h1>
    <p>Your help ticket has been submitted.</p>
    <?php
    // Database connection info
    $servername = 'localhost'; // who is hosting the sql server
    $username = "otherUser";        // MariaDB username
    $password = "other";      // MariaDB password
    $dbname = "org";          // name of database we are using

    // connect to database
    $conn = new mysqli('localhost', $username, $password, $dbname);


        // if they sent a post request (used the form)
    if ($_SERVER["REQUEST_METHOD"] == "POST") {
        // grab email and described issue
        $email = $_POST['email'];
        $issue = $_POST['issue'];

        // let the customer know we will get back to them
        echo "<p>A customer service agent will reach out to you at $email soon</p>";

        # add information to database
        $sql = "INSERT INTO help_tickets (email, issue) VALUES ('$email', '$issue')";
        $conn->query($sql);

    } else {
    echo "<p>Request method is not POST.</p>";
}

    // close connection to database
    $conn->close();
    ?>

    <p><a href="customer_service.php">Submit another ticket</a></p>
    <p><a href="index.html">Back to Home</a></p>
</body>
</html>
```
Notice how when it grabs from POST it does not validate. If we run this through our script, it outputs:
```
<!DOCTYPE html>
<html>
<head>
</head>
<body>
    <h1>Thank You!</h1>
    <p>Your help ticket has been submitted.</p>

    <?php



    // Database connection info
    $servername = 'localhost'; // who is hosting the sql server
    $username = "otherUser";        // MariaDB username
    $password = "other";      // MariaDB password
    $dbname = "org";          // name of database we are using

    // connect to database
    $conn = new mysqli('localhost', $username, $password, $dbname);


        // if they sent a post request (used the form)
    if (htmlspecialchars($_SERVER["REQUEST_METHOD"]) == "POST") {
        // grab email and described issue
        $email = htmlspecialchars($_POST['email']);
        $issue = htmlspecialchars($_POST['issue']);

        // let the customer know we will get back to them
        echo "<p>A customer service agent will reach out to you at $email soon</p>";

        # add information to database
        $sql = "INSERT INTO help_tickets (email, issue) VALUES ('$email', '$issue')";
        $conn->query($sql);

    } else {
    echo "<p>Request method is not POST.</p>";
}

    // close connection to database
    $conn->close();
    ?>

    <p><a href="customer_service.php">Submit another ticket</a></p>
    <p><a href="index.html">Back to Home</a></p>
</body>
</html>
```
This script, as you will see below is now more resistant to XSS attacks when put through this solution script.

#### Reflected XSS
In this case, we will be using the below javascript enclosed in html <script> tags to redirect the user to this site. On the submission page, php script [here](https://github.com/shselbst/DDoS-IPS/blob/cee0cd9e7feab64f6e6925810b1cb79a89fc388d/Application%20Code/submit_ticket.php) displays the user's email back to them, but it does not validate that field at all, so we can enter some javascript in the email field as shown below.
```html
<script>window.location.href = 'https://github.com/shselbst/DDoS-IPS/wiki/Security-Solution';</script>
```
![Screenshot (24)](https://github.com/user-attachments/assets/5f713898-38c0-49d0-bfef-14140c7e7fbd)

It is difficult to show here, but when the user presses submit, they see the submitted ticket screen for a brief second before being redirected to this page.
##### Solution
The solution for this is incredibly simple and can be done in less than one line of code. The method [htmlspechialchars](https://www.php.net/manual/en/function.htmlspecialchars.php) takes some string as a parameter and replaces all instances of html significant characters like "<" and ">" with HTML entities, or string representations of these characters. Thus, our script above won't actually be rendered as javascript since the "<" and ">" will not be picked up by the HTML.  We do this via the previously mentioned script.

We replace this line in submit_ticket.php 
```php
$email = $_POST['email'];
```
```php
$email = htmlspecialchars($_POST['email']);
```
Now instead of being redirected we see the following on the next page:
![Screenshot (26)](https://github.com/user-attachments/assets/f40f2e6d-b685-4891-93f8-cfe561c69dc0)

#### Stored XSS
With stored XSS, we will also be redirecting users to our website, but now we will do it for anyone who visits the website. Note that the website displays the recent issue submissions by other users, a great tool for telling if everyone is having an issue or just you. However, because whatever is stored as an "issue" in the help ticket database is retrieved on this page for all users, if we submit some javascript as our issue, that javascript will execute for every visitor unless we validate and normalize input. 

Typically when someone views the submission page it looks like this: 
![Screenshot (27)](https://github.com/user-attachments/assets/8de00b98-65ea-4873-97b6-7dff2fee345a)

note: we assume that at this point the script utilizes prepared statements as a solution to sql injection for demonstration of this vulnerability
Let us submit the same javascript from the reflected XSS example as an issue: 
![Screenshot (28)](https://github.com/user-attachments/assets/9a9e5928-b091-4459-b685-e79d66e0ee83)

Observe the javascript now is in our SQL table: 
![Screenshot (29)](https://github.com/user-attachments/assets/6e8298e5-e43d-4ca2-9c28-3952750bccd8)

Just like before it is a bit difficult to show, but since this javascript in "<script>" tags is now displayed on every user's browser, everyone who visits the site will be redirected. In this case, we are also applying a denial of service to the customer service portion of the website.


##### Solution
To solve this issue, we must do the same as with the reflected XSS solution and add **htmlspecialchars** around all places in which we grab this variable from the POST superglobal array. We do this via the earlier script. 

```
 $issue = $_POST['issue'];
```
becomes
```
 $issue = htmlspecialchars($_POST['issue']);
```
and 
```
 echo "<br />".$row['issue']."<br />";
```
becomes
```
 echo "<br />".htmlspecialchars($row['issue'])."<br />";
```

Now, when we submit new tickets, we see the following page:
![Screenshot (30)](https://github.com/user-attachments/assets/dd765949-6b81-483a-b8fb-dc544eda2998)

Thus, our solution works.

#### Further XSS protection: 
We can also use the WAF we created earlier to implement an anti-xss rule. 

1. Navigate to the Rules tab of your Web ACL
2. Click Add rule and create your own rule 
![Screenshot (15)](https://github.com/user-attachments/assets/5c2fb9cb-3d94-4b34-aec6-78f0fe0327b8)
3. Name your rule something like "block_xss"
4. Alter the "If a request matches the statement" section to inspect the URI path with a match type of "Contains XSS injection attacks"
![Screenshot (31)](https://github.com/user-attachments/assets/baad40b7-7872-46a0-a06e-af7c2cd6104d)
5. Make sure you have selected "Block" in the Action section
6. Finish creating your rule

This should now block most requests to the web server which may contain XSS attempts.

### Other Solutions
There are parts of this organization configured in the [organization deployment](https://github.com/shselbst/DDoS-IPS/wiki/Organization-Deployment) stage of this project which are not covered here. Proof of their functionality typically can be found in the [organization testing](https://github.com/shselbst/DDoS-IPS/wiki/Organization-Testing) page or even in the troubleshooting section of the [Wiki Home page](https://github.com/shselbst/DDoS-IPS/wiki) page. 

The purpose of these solutions can be found in the "Features" Section of the [README.md](https://github.com/shselbst/DDoS-IPS/blob/main/README.md)
