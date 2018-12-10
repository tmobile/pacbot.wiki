# PacBot Installer

## Overview
This page describes the steps to install PacBot. PacBot is built to be deployed in AWS mostly using managed services. There are 3 major components in PacBot.  

```
PacBot Rule Engine                  : CloudWatch Rules, Lambda, AWS Batch, AWS ElasticSearch

PacBot Web Application (UI & APIs)  : AWS ECS, Fargate, AWS ElasticSearch, RDS

PacBot Inventory Collector          : Cloudwatch Rules, AWS Batch, AWS ElasticSearch, Redshift, RDS
```

**List of AWS resources that will be created by the installer.**

  * IAM Roles
  * IAM Policies
  * S3 Bucket
  * RDS
    * MySQL 5.6.X
  * Elasticsearch Service
    * Elasticsearch version 5.5
  * Redshift
    * Single Node
  * Batch
    * Compute environments, Job Definitions and Job Queues
  * Elastic Container Registry
    * Repositories - for batch job, API and UI
  * Elastic Container Service - [AWS Fargate](https://aws.amazon.com/fargate/)
    * Clusters - for APIs, UI and Batch
    * Task Definitions - for APIs and UI
  * Lambda Functions
    * SubmitBatchJob and SubmitRuleJob
  * CloudWatch Rules
  

## Installation Process
1. Installer will launch above listed AWS services and configure them.
2. It will build->package->deploy PacBot code.
3. Load schema for RDS and load default configuration data.


* [Prerequisites](#prerequisites)
* [Install](#install)
* [Limitations](#limitations)

## Prerequisites
PacBot installer built using Python and Terraform. For the installer to run, you would need to have below listed dependencies installed correctly.

* Software Dependencies:
   1. Python supported version 2.7.5
   2. Install pip module
   3. List of pip modules to install.  
      * awscli
      * boto3
      * click
      * docker
      * progressbar
      * python-terraform
      * termcolor
      * gitpython
      * npm
  
   4. Install latest versions of
      * Terraform
      * Docker
      * Java
      * Maven
  
* AWS IAM Permission
   Installer would need an IAM account to launch and configure the AWS resources. To keep it simple you can create an IAM account with full access to above listed AWS service or temporarily assign Poweruser/Administrator permission. After the installation, you can remove the IAM account.


## System Setup To Run Installer

1. Installer System: 
  ```
      Recommended to use Amazon Linux / CentOS 7 / Ubuntu
  ```
2. System Configurations: 
  ```
      Recommended instance type: t2.large (Minimum 8GB memory)
      VPC: Same as where PacBot is desired to be installed
  ```
3. Install Git
   
```
    sudo yum install git
```

4. Install Pip & required modules
```
    sudo yum install -y epel-release python-pip
    sudo pip install -r requirements.txt
```

5. Install other dependencies
```
     sudo yum -y install java-1.8.0-openjdk npm docker maven wget unzip mysql
     sudo systemctl start docker
```

6. To install terraform, download the latest version
```
     wget https://releases.hashicorp.com/terraform/0.11.8/terraform_0.11.8_linux_amd64.zip
     unzip terraform_0.11.8_linux_amd64.zip
     mv terraform /bin/
```

7. To install UI build dependencies, please click [here](https://github.com/tmobile/pacbot/wiki/UI-Development-&-Build)



## Install


1. Clone the repo
```
    git clone git@github.com:tmobile/pacbot.git
```

2. Configure resource.json - Mandaory Changes
```
   Update the following in the resource.json
   VPC ID
   VPC CIDR
   SUBNET IDS (2 Subnets are required. The second subnet is just for Redshit HA. Both the subnets should not in same AZ.)
```

3. Configure resource.json - Optional Changes
``` 
  Resource.json contains default values for all the AWS resources that will be created by PacBot. If you would like to change it then
  1. Update the names in following sections of the resource.json
      S3Buckets
      RDSInstances
      Redshift
      ES Repository
  2. In OSS-API & OSS-UI sections, change only the cluster name
```

4. Run the installer. (Go grab a coffee now :), it would take a while to provision the AWS resources)
```
    sudo python setup_pacman.py install
```
5. Tail the installation logs
```
    tail -1000f /var/log/pacman/pacman-installation.log

```

**Once the installation is complete, go to the PacBot ELB URL to access the web application. Use the default credentials**
  * Admin User : admin@pacbot.org / pacman
  * Readonly User : user@pacbot.org / user

## Uninstall
```

sudo python setup_pacman.py destroy

```
'destroy' will terminate all the resources created during the installation.

## Troubleshooting
Installation issues will be mostly around permissions and dependencies required by the installer. Please make sure all the dependencies are installed correctly before installing PacBot. If you missed any and the installer throws error half way through, the best option would be to run the destroy and then install again.

_The installer was the latest addition to the project. It is still in its infancy. Nevertheless you should be able to get everything up and running with a little help from a cup of coffee._ 😄 


## Adding New AWS Accounts to PacBot to Monitor


1. **IAM Role Changes**
   The account where PacBot is installed is called base account. The accounts that are monitored by PacBot is called client account.

    * Client Account Change: Create an IAM role named pacbot_ro and attach ReadOnlyAccess, AmazonGuardDutyReadOnlyAccess & AWSSupportAccess policies. Allow pacbot_ro from the base account to assume this role.
      Sample trust configuration for pacbot_ro role is here
        ```javascript
        {
          "Version":"2012-10-17",
          "Statement":[
            {"Effect":"Allow",
            "Principal":{
              "AWS":["arn:aws:iam::Base_Account_ID:role/pacbot_ro"]
              },
              "Action":"sts:AssumeRole"
              }]
          }
        ```

    * Base Account Change: Fetch client account pacbot_ro role arn and update pacbot_ro policy which is associated with pacman_role in Base account. Sample pacbot_ro policy, 
        ```javascript
        {
          "Version":"2012-10-17",
          "Statement":[
            {"Sid":"",
            "Effect":"Allow",
            "Action":"sts:AssumeRole",
            "Resource":["arn:aws:iam::Client_Account_ID_1:role/pacman_ro","arn:aws:iam::Client_Account_ID_2:role/pacbot_ro"]
            }]
        }
        ```


2. **Cloudwatch Rule Changes**
*  Update "**accountinfo**" value (in _Constant (JSON text)_ of cloudwatch rule) with new client account ids in cloudwatch rule named "**AWS-Data-Collector**". Sample configuration is 
  `{"encrypt":false,"value":"Base_Account_ID,Client_Account_ID_1,Client_Account_ID_2","key":"accountinfo"}`

```
New AWS account management page with features to add remove accounts is being developed. Watch out this section for the updates. Till then you have to configure it manually
```


## Limitations:
   * Current version supports only AWS stack.
   * AWS Fargate is not available in all AWS regions.
Please visit  [AWS Region Table](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) for more information on AWS regions and services.
