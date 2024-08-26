# This page displays successful function of the features of the organization deployed for testing of the security solution

## Navigating and using the organization's web page: 
### Home-page: 
[Home Page Screenshot](https://github.com/user-attachments/assets/c3674bdb-fe31-4603-b770-6b6cbb6f13f2)
### Go To Customer Service:
[Customer Service Screenshot](https://github.com/user-attachments/assets/cb6376e4-3448-49bb-b98a-3eaf70149610)
#### Submitting a ticket
- [Ticket to Submit](https://github.com/user-attachments/assets/d0333385-8c6d-4913-8d0c-2568e850152e)
- [Ticket was submitted](https://github.com/user-attachments/assets/fc2c3acd-f7de-4feb-8ca4-b5f94c27f924)
- [Ticket Stored in Database](https://github.com/user-attachments/assets/74616831-d504-472e-a95c-6e13c867d3d3)
### Go to Sales:
[Sales Page](https://github.com/user-attachments/assets/2119b12b-b19f-4483-a656-254f02e758fe)
#### Selecting an item:
- [Item and Quantity Selected](https://github.com/user-attachments/assets/ddf501cf-5bc4-4df4-967d-195f20e20744)
- [Order-processing screen](https://github.com/user-attachments/assets/c0523580-e554-4872-9a89-34feb633a5c9)
- Order confirmation screen is currently not in service due to issues connecting with the internal database; these issues have been discussed with the professor, and he is okay with just showing that there is some communication between this instance and the host of the database as seen below



## Promotional Materials bucket
### All materials are present and available via URL:
- [Items in Bucket](https://github.com/user-attachments/assets/f5ad311b-54ab-497b-b39e-e27f5e8eb2c8)
- Items by URL
  - [Telescope1](https://55-org-marketing1.s3.amazonaws.com/telescope1.jpeg)
  - [Telescope2](https://55-org-marketing1.s3.amazonaws.com/telescope2.jpeg)
  - [Telescope3](https://55-org-marketing1.s3.amazonaws.com/telescope3.jpeg)
  - [Logo](https://55-org-marketing1.s3.amazonaws.com/telescopelogo.jpg)
## HR & Marketing Bucket
### All materials are present and inaccessible via URL:
- [Items in Bucket](https://github.com/user-attachments/assets/64f70dbc-74f5-4a46-b361-ca51eafdd6fd)
- Items are inaccessible via URL:
  - [Resume1](https://55-org-hr-and-management.s3.amazonaws.com/applicant_resumes/Resume1.pdf)
  - [Resume2](https://55-org-hr-and-management.s3.amazonaws.com/applicant_resumes/Resume2.pdf)
  - [Resume3](https://55-org-hr-and-management.s3.amazonaws.com/applicant_resumes/Resume3.pdf)


## Admin EC2 Instance Located on Internal Subnet
### Successful RDP from local machine
- Logging in: [image](https://github.com/user-attachments/assets/ef9d4022-b97a-4703-a945-b2aadbd234ae)
- Successful Log in: [image](https://github.com/user-attachments/assets/1f54d963-3e08-4362-802e-8730f37f7120)
### Able to SSH into EC2 Instance located in the external subnet using private IP
- [SSH into Sales & Customer Service Instance with successful "ls"](https://github.com/user-attachments/assets/4c4d48c3-14fa-4f1e-b265-019433431cf5)
### Able to SSH into EC2 Instance located in the internal subnet using private IP
- [SSH into Inventory and Sales Instance with successful description of inventory database](https://github.com/user-attachments/assets/bd7aa114-ad75-4f20-89f8-be3e8a148919)
### Communication from Internal Admin to EC2 in Internal Subnet blocked by Security Group
![Screenshot (42)](https://github.com/user-attachments/assets/8ec43d06-806c-42b4-b5a2-dbd82d242526)
### Successful Communication from Internal Admin to External Subnet
![Successful Pings](https://github.com/user-attachments/assets/a70f130c-16d4-4384-ad14-b118e7c585c1)

## VPC Isolation
### Unsuccessful communications from IP outside VPC to internal subnet: [image](https://github.com/user-attachments/assets/daf6d55d-1b49-4da9-a6de-458202dc2dc7)
### Successful communications to public IP of Instance within external subnet from IP outside VPC: [image](https://github.com/user-attachments/assets/8f107123-2251-47bc-b7c3-ba4f46ee4f01)



















