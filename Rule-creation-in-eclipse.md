# PacBot Rule Creation

## Create Federated/Managed Custom Rules in PacBot

To create federated/managed custom rules in pacbot follow below steps.
### Step 1:

Go to Eclipse(Package Explorer)-->Right click-->New-->Maven-->Maven Project

### Step 2:
Copy paste the pom.xml from OSS aws-rules into your pom.xml along with your project details

Note: Make sure your pom has the groupid,artifactid and name as of your project details

### Step 3:
1.Create a java class and extend the base class from the batch commons</br>

2.Override the execute and getHelpText methods</br>

3.Add the class annotation as @PacmanRule with its key,desc and severity as shown below</br>

<img src="images/SampleRule.PNG">

### Step 4:
1.Have RuleExecutor.main method from the rule-engine in your main method for local execution to test your code as shown

<img src="images/RuleExecutor.PNG">

### Step 5:
Go to Debug configuration-->Java Application-->New-->give class name-->select project-->select the class as shown
<img src="images/debugConfig.PNG">

### Step 6:
Go to Debug configuration-->Java Application-->select the class you mentioned earlier
<img src="images/envConfig.PNG">



