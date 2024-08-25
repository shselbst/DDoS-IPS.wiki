## Welcome to the DDoS-IPS wiki!
### Project Overview
This project seeks to provide a cloud-based cybersecurity solution to help defend an online cloud-based organization against standard Distributed Denial of Service attacks and common web application exploits. Through a combination of features listed below such as Web Access Firewall Access Control Lists and network compartmentalization, this solution provides a resilient foundation within in which nearly any AWS Web-based organization may be built. This project does not provide a comprehensive cybersecurity solution for all vulnerabilities of all kinds, for that is impossible. Services like logging, intrusion detection, in-transit and at-rest encryption, and security assessments are outside the scope of this project and thus are not included. It is vital for businesses and organizations to safeguard their web-based operations from the reality of nearly constant cyber threats, so this project attempts to provide the tools necessary to ensure confidentiality, integrity, and availability in web applications. 


* See [General Information Page](https://github.com/shselbst/DDoS-IPS/wiki/DDoS%E2%80%90IPS-Wiki-Home) for general information on the solution and relevant documentation as well as tutorials

 * See [Target Organization Page](https://github.com/shselbst/DDoS-IPS/wiki/DDoS%E2%80%90IPS-Wiki-Target-Organization) for information on the example organization this solution will be deployed on for testing and proof of efficacy.

* See [Organization Deployment Page](https://github.com/shselbst/DDoS-IPS/wiki/Organization-Deployment) for information on how to deploy the example organization

* See [Organization Functionality Testing Page](https://github.com/shselbst/DDoS-IPS/wiki/Organization-Testing) for information on what interaction with and within the organization looks like

* See [References Page](https://github.com/shselbst/DDoS-IPS/wiki/Other-References) for information used in developing this project like tutorials and documentation

### Features & System Design
![SystemDesign](https://github.com/user-attachments/assets/8cb32b36-d555-4832-a341-10ef88be0dba)

#### VPC & Subnets
#### Security Groups
#### S3 Bucket Rules
#### AWS WAF ACL
#### XSS Input Validation Script

### Other notes:
Notice that application code does not contain prepared statements in all cases. For purposes of testing cloud security solutions this was removed. Feel free to refer to the [solutions page](https://github.com/shselbst/DDoS-IPS/wiki/Security-Solution) where I stress the importance of prepared statements but also the fact that there is no tool to insert prepared statements into the application code and so they were omitted from being an explicit part of the solution tools in favor of cloud-based solutions. However, they should be used in tandem. It is due to time limitations and interests of testing our solutions that they are not included in every aspect of the application code here.

Application code may vary slightly between what is listed in a particular page and what is listed on the home page of this repo. This is because code was often changed to be less or more secure in order to test or demonstrate specific vulnerabilities and solutions. What worked to show one vulnerability may not have worked for another and so the code you see when looking at each section will be different. These inconsistencies are intentional. 