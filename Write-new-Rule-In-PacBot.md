To write new rule in PacBot user has to perform below steps.

1. Create Rule Class using any editor  [Rule Class Creation](https://github.com/tmobile/pacbot/wiki/Development-Of-New-Rule-In-PacBot#pacBot-rule-creation) : Create the custom rule from the maven project
2.Configure Rule using Admin [Rule/Policy configuration](https://github.com/tmobile/pacbot/wiki/Admin-Features#Policy) : Configure the policy from the PacBot admin page
3. Visualize Policy compliance using PacBot Dashboards

[Troubleshooting](https://github.com/tmobile/pacbot/wiki/Admin-Features#rule-troubleshooting) : If you are not able to see the rule result then go to troubleshoot page 


#  Rule Class Creation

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

4.Add your business logic inside the execute()

<img src="images/SampleRule.PNG">

### Step 4:
1.Have RuleExecutor.main method from the rule-engine in your main method for local execution to test your code as shown

<img src="images/RuleExecutor.PNG">

NOTE: [You can test it from your main method thoroughly by just providing necessary params and calling the execute method](https://github.com/tmobile/pacbot/wiki/Development-Of-New-Rule-In-PacBot#main-method-test) but it will not post the data to ES.**[Recommended]**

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

NOTE : Before configuring, please thoroughly test your code from [Main method](https://github.com/tmobile/pacbot/wiki/Development-Of-New-Rule-In-PacBot#main-method-test) to avoid posting wrong data to the ES **[Recommended]**

### Step 8:
After the configuration-->go to admin-->select your rule at the left->copy the ruleParams as shown
<img src="images/adminRuleParams.PNG">

### Step 9:
Go to Eclipse now-->debug configuration-->Java Application-->Select the class which you wanted to test-->add the arguments as shown below-->apply-->debug
<img src="images/arguments.PNG">

## Main Method Test
<img src="images/mainMethodTest1.PNG">

NOTE : If you want to test it this way then you can avoid the steps from 7 to 9.
After your full fledged test then you can go with 7 to 9 steps







