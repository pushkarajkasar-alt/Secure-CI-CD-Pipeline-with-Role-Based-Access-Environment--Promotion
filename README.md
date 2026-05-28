Secure CI/CD Pipeline with Role-Based Access

Project Overview

This project demonstrates a secure multi-stage CI/CD pipeline using Jenkins, GitHub, and AWS EC2. The pipeline includes environment isolation and role-based access control to improve deployment security and operational reliability.

Objective

The objective of this project is to design a secure deployment pipeline with:

* Role-based access control
* Multi-stage deployment (Dev → Staging → Production)
* Manual approval before production deployment

Architecture Overview

GitHub → Jenkins → EC2 Environments

Technologies Used

* Jenkins
* GitHub
* AWS EC2
* IAM
* Linux

Implementation Steps

Step 1 — Application Setup

* Created a sample web application
* Hosted application source code on GitHub

Step 2 — Jenkins Pipeline Design

Configured Jenkins pipeline stages:

* Build
* Unit Testing
* Deploy to Development
* Deploy to Staging
* Manual Approval
* Deploy to Production

Step 3 — Role-Based Access Control

* Configured Jenkins user roles
* Developer role with restricted access
* Admin role for production approval
* Enabled approval gate before production deployment

Step 4 — Environment Isolation

Separate EC2 instances were created for:

* Development Environment
* Staging Environment
* Production Environment

Security Improvements

* Restricted production access
* Controlled deployments
* Reduced human errors
* Improved deployment security
  
* Benefits

* Secure CI/CD workflow
* Automated deployment process
* Better access management
* Improved application reliability

Conclusion

This project enhances deployment security and reliability through structured CI/CD practices using Jenkins and AWS cloud services.
