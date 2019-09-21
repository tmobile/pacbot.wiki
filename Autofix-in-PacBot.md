# Autofixes (Automatic remediations)
This feature automatically fixes AWS violations detected by PacBot. This will send warning emails to user/owner before applying fixes, based on the number of warning emails and the waiting period specified in the properties for the Autofix. When the waiting period is over, then Rule Engine (RE) will backup the old configurations and then fix the resource. After the fix, it will send an Autofix action email to the owner.
### Autofix reminder email with the subject "PacBot Autofix - S3 bucket detected with anonymous access"
<img src="images/ReminderMail.png">

### Autofixed email with the subject "PacBot Autofix action - S3 bucket policy with anonymous read/write access restored back"
<img src="images/AutofixMail.png">

#### NOTE:
Click [here](https://github.com/tmobile/pacbot/wiki/Notification-Service) to learn how to receive autofix emails in PacBot.

### We have provided the Autofix feature for below rules in release 1.3
1. [EC2 instances should not have any publicly accessible ports](https://github.com/tmobile/pacbot/wiki/Policies#ec2-instances-should-not-have-any-publicly-accessible-ports)

2. [Non whitelisted S3 buckets should not be publicly accessible](https://github.com/tmobile/pacbot/wiki/Policies#non-white-listed-s3-buckets-should-not-be-publicly-accessible)


### We have provided the autofix feature for below rules in release 1.4
1. [Application ELB should not be exposed to internet](https://github.com/tmobile/pacbot/wiki/Policies#ELB-should-not-be-exposed-to-internet)

2. [ClassicELB should not be exposed to internet](https://github.com/tmobile/pacbot/wiki/Policies#ELB-should-not-be-exposed-to-internet)

3. [Redshift attached Security Group should not be publicly accessible](https://github.com/tmobile/pacbot/wiki/Policies#Redshift-attached-Security-Group-should-not-be-publicly-accessible)

### We have provided the autofix feature for below rules in release 1.5
1. [RDS database endpoints should not be publicly accessible](https://github.com/tmobile/pacbot/wiki/Policies#RDS-database-endpoints-should-not-be-publicly-accessible)

2. [Elastic Search endpoint should not be open to internet](https://github.com/tmobile/pacbot/wiki/Policies#Elastic-Search-endpoint-should-not-be-open-to-internet)

3. [Security groups should not be in unused state](https://github.com/tmobile/pacbot/wiki/Policies#Security-groups-should-not-be-in-unused-state)

### We have provided the autofix feature for below rule in release 1.6
1. [Elastic Ip should not be in unused state](https://github.com/tmobile/pacbot/wiki/Policies#RDS-database-endpoints-should-not-be-publicly-accessible)

#### NOTE:
[Click here to know how to write new autofix in pacbot?](https://github.com/tmobile/pacbot/wiki/Write-a-new-Autofix-in-PacBot)

## Steps to use the above autofix are as follows
### Step1 : 
Execute this SQL query

```
SELECT * FROM `pac_config_properties` WHERE application = 'rule' AND PROFILE='prd' AND label='latest';
```

### Step2 : 
After the query execution, search for these properties and update the values as mentioned below

```
pacman.auto.fix.mail.cc.to = Enter the comma separated email id to whom you want to send the autofix emails
pacman.auto.fix.orphan.resource.owner =Enter the email id. If the resource is not having the owner then the email will send to this address
autofix.whitelist.accounts.PacMan_S3GlobalAccess_version-1_S3BucketShouldnotpubliclyaccessble_s3 = Enter the comma seaparted account number for which you want to do the autofix
pacman.auto.fix.max.email.notifications = Enter the number of auto generated notification email you want to send before autofix to the owner/user Ex:2
```


## Steps to enable the autofix for above rules are as follows
### Step1 : 
Go to Admin page-->Rules-->Search for "Non whitelisted S3 buckets should not be publicly accessible" or the rule you want to enable autofix --> click on actions-->Edit

<img src="images/searchS3PublicRule.PNG">

### Step2 : 
Enter the fixKey as the value given in the autofix class
<img src="images/fixKey.PNG">


### Step3 : 
Click on the Enable autofix checkbox and Update

<img src="images/enableAutofixS3.PNG">


## NOTE : 
Follow the same for EC2 instances should not have any publicly accessible ports.

