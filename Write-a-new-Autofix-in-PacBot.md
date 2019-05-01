You have to perform the autofix, for the rules which you have already written and which has some violations.
[Link to Create New Rule](https://github.com/tmobile/pacbot/wiki/Write-a-new-Rule-in-PacBot)

Follow below steps to write a new autofix in PacBot.
1. [Create Autofix class using JAVA editor ](https://github.com/tmobile/pacbot/wiki/Write-A-New-Autofix-In-PacBot#create-autofix-class)

2. [Eanble Autofix for the Rule from PacBot Admin page](https://github.com/tmobile/pacbot/wiki/Admin-Features#policy)

4. [Troubleshooting](https://github.com/tmobile/pacbot/wiki/Admin-Features#rule-troubleshooting) 


#  Create Autofix Class

##To create a custom autofix class in PacBot follow below steps
### Step 1:

Go to Eclipse(Package Explorer)-->Right click-->import Rule Engine-->import batch commons

### Step 2:
1.Create a java class and extend the BaseFix class from the batch commons

2.Override the executeFix,backupExistingConfigForResource,isFixCandidate and addDetailsToTransactionLog methods

3.Add the class annotation as @PacmanFix with its key,description as shown below
<img src="images/SampleAutoFix.PNG">
4.Add your autofix logic inside the executeFix()

5. Add your backup functionality inside the backupExistingConfigForResource to store the old configuration before autofx

6. Add the logic to find whether the resource is a fixable candidate in isFixCandidate method before autofix

7.Add the logic inside addDetailsToTransactionLog, which helps sending transactions

### Step 3:
In progree