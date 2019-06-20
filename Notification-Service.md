# Notification Service

Notification will allow users to send Issue- Asset details in a email.Also while sending the autofix mails.
It supports both open and non open relay servers.

[Open relay server configurations](https://github.com/tmobile/pacbot/wiki/Notification-Service#open-relay-server)

[Non open relay server configurations](https://github.com/tmobile/pacbot/wiki/Notification-Service#non-open-relay-server)

# Open Relay Server 

## Configuration steps for open relay server

### Step 1:
Go to the table `pac_config_properties`, find the below cfkey's and update the values as follows.

```
spring.mail.host = Enter the mail server
spring.mail.port = Enter the port
spring.mail.protocol = smtp 
spring.mail.defaultEncoding = UTF-8 
spring.mail.username = Enter the mail address, it can be your from mail address
spring.mail.password = Since it is a open relay server, you don't have to give the password or you can enter dummy value
spring.mail.properties.mail.smtp.auth = you can make it true or false
spring.mail.properties.mail.smtp.ssl.trust = Enter the mail server
spring.mail.properties.mail.smtp.starttls.enable = true
spring.mail.test-connection = false
 
```


# Non Open Relay Server

## Configuration steps for non open relay server

### Step 1:
Go to the table `pac_config_properties`, find the below cfkey's and update the values as follows.

```
spring.mail.host = Enter the mail server
spring.mail.port = Enter the port
spring.mail.protocol = smtp 
spring.mail.defaultEncoding = UTF-8 
spring.mail.username = Enter the mail address, it can be your from mail address
spring.mail.password = Enter the password 
spring.mail.properties.mail.smtp.auth = true
spring.mail.properties.mail.smtp.ssl.trust = Enter the mail server
spring.mail.properties.mail.smtp.starttls.enable = true
spring.mail.test-connection = false
 
```


# Steps to go to Issue Details Page
### Step 1:
Go to the overview page and click on the total violations
<img src="images/TotalViolations.PNG">

### Step 2:
Click on any of the issue id and click on the email issue icon

<img src="images/issueId.PNG">

<img src="images/emailIssue.PNG">

### Step 3:
Enter the from and to addresses and click send,then you will see mail sent successfully message
<img src="images/emailAddress.PNG">

<img src="images/emailSuccess.PNG">

