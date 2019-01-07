1. [Rule Class Creation](https://github.com/tmobile/pacbot/wiki/Development-Of-New-Rule-In-PacBot#pacBot-rule-creation)
2. [Rule/Policy Creation](https://github.com/tmobile/pacbot/wiki/Admin-Features#Policy)
3. [Troubleshooting](https://github.com/tmobile/pacbot/wiki/Admin-Features#rule-troubleshooting)


# PacBot Rule Creation

## Create Federated Custom Rule in PacBot

To create federated custom rule in pacbot follow below steps.
### Step 1:

Go to Eclipse(Package Explorer)-->Right click-->New-->Maven-->Maven Project

### Step 2:
Copy paste the pom.xml from OSS aws-rules into your pom.xml along with your project details

Note: Make sure your pom has the groupid,artifactid and name as of your project details

### Step 3:
1.Create a java class and extend the BaseRule class from the batch commons

2.Override the execute and getHelpText methods

3.Add the class annotation as @PacmanRule with its key,desc and severity as shown below

<img src="images/SampleRule.PNG">

### Step 4:
1.Have RuleExecutor.main method from the rule-engine in your main method for local execution to test your code as shown

<img src="images/RuleExecutor.PNG">

NOTE: [You can test it from your main method thoroughly by just providing necessary params and calling the execute method](https://github.com/tmobile/pacbot/wiki/Rule-Creation-In-Eclipse#main-method-test) but it will not post the data to ES.**[Recommended]**

### Step 5:
Go to Debug configuration-->Java Application-->New-->give class name-->select project-->select the class as shown
<img src="images/debugConfig.PNG">

### Step 6:
Go to Debug configuration-->Java Application-->select the class you mentioned earlier-->click environment tab--enter the BASE_AWS_ACCOUNT and ES_URI as shown
<img src="images/envConfig.PNG">

NOTE : BASE_AWS_ACCOUNT is required in the env only when you describing the client in your code,otherwise can't create the client exception will come.
ES_URI is to get the inventory and to post the issues 

### Step 7:
Configure your rule in PacBot [Rule configuration steps from admin page](https://github.com/tmobile/pacbot/wiki/Admin-Features#Policy)

NOTE : Before configuring, please thoroughly test your code from [Main method](https://github.com/tmobile/pacbot/wiki/Rule-Creation-In-Eclipse#main-method-test) to avoid posting wrong data to the ES **[Recommended]**

### Step 8:
After the configuration-->go to admin-->select your rule at the left->copy the ruleParams as shown
<img src="images/adminRuleParams.PNG">

### Step 9:
Go to json online editor-->paste your json and remove the white space if any
<img src="images/jsonParams.PNG">

NOTE : Make sure there should not be any space between the alexakeyword's value and ruleType's value, otherwise error will throw

### Step 10:
Go to json escape online tool-->paste your json string to escape here
<img src="images/escapeEditor.PNG">


Scroll down and copy the escaped string
<img src="images/escapedString.PNG">

### Step 11:
Go to Eclipse now-->debug configuration-->Java Application-->Select the class which you wanted to test-->add the arguments as shown below-->apply-->debug
<img src="images/arguments.PNG">

## Main Method Test
<img src="images/mainMethodTest1.PNG">

NOTE : If you want to test it this way then you can avoid the steps from 7 to 11.
After your full fledged test then you can go with 7 to 11 steps







