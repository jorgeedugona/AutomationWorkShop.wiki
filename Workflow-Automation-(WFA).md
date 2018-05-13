Workflow Automation (WFA)

## Step 1. 
Logging into WFA as Operator, Enter the below URL in the browser.  
**WFA Services URL:** `https://str9-wfa4.stratus9.co.uk`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Logging.PNG" alt="Logging into WFA"/>
</p>

## Step 1.2 
Enter the username and password for OperatorX (e.g Operator1). 

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Logging-Operator.PNG" alt="Logging WFA as Operator"/>
</p>

## Step 1.3 
Take a look at the number of workflows that are available.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Automation-Operator-View.PNG" alt="WFA Operator's View"/>
</p>

## Step 2. 
Create a Volume using "Create a Clustered Data ONTAP Volume" workflow.  

## Step 2.1 
Click on the **"Storage Provisioning"** category.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Storage-Provisioning.PNG" alt="WFA Operator's View"/>
</p>

## Step 2.2 
Click on the "Create a Clustered Data ONTAP Volume" workflow.

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Create-Cluster-Data-Ontap-Volume0.PNG" alt="WFA Operator's View"/>
</p>

## Step 2.3 
Select "str9-nacho" from the **"Cluster"** drop-down, "AutomationX" SVM from the **"Storage Virtual Machine"** drop-down, "flexvol" from the **Extended Volume Style** drop-down and enter 1 in the "Volume Size (GB)" field. Click Execute to run the workflow.

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Create-Cluster-Data-Ontap-Volume1.PNG" alt="WFA Operator's View"/>
</p>


<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Create-Cluster-Data-Ontap-Volume2.PNG" alt="WFA Operator's View"/>
</p>

## Step 2.4 
Check the volume was created using the PowerShell console with `Get-Ncvol -Vserver AutomationX` (e.g Automation4)

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-POSH-Get-NcVol.PNG" alt="WFA Operator's View"/>
</p>

## Step 3
Clone an existing Workflow.
## Step 3.1
Logout from WFA and Log back in as an Architect (e.g. Architect1).

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Logging-Architect.PNG" alt="WFA Operator's View"/>
</p>

## Step 3.2
Take a look at the Architect view and the new tabs available (e.g. Designer and Storage Automation Store).

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Automation-Architect-View.PNG" alt="WFA Operator's View"/>
</p>


## Step 3.3
Go to the **Designer** tab and select the **Workflows** section. Search for the **"Create a Clustered Data ONTAP Volume"** workflow and right-click on it. From the drop-down choose the **Clone** option. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow.PNG" alt="WFA Operator's View"/>
</p>

## Step 3.4
A new cloned workflow will be created with the suffix **"-Copy(1)"**.

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-View.PNG" alt="WFA Operator's View"/>
</p>


## Step 4
Improve the cloned workflow. 
## Step 4.1
Click on the **User Inputs** sub-tab and double click on the **VolumeSizeInGB** variable. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Inputs-View.PNG" alt="WFA Operator's View"/>
</p>

## Step 4.2
The below window will appear.  

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Variable-View.PNG" alt="WFA Operator's View"/>
</p>

Click on the **Type** drop-down and select the **enum** option.
<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Enum.PNG" alt="WFA Operator's View"/>
</p>

## Step 4.3
Enter the following values `1,2,3,4,5,6,7,8,9,10` in the **Enum Values:** field and tick the **Lock Values:** box as it is showed in the below image. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-LockValues.PNG" alt="WFA Operator's View"/>
</p>

## Step 4.4
Save the changes by clicking on **"OK"** and **"SAVE"**.

## Step 4.5
To rename the Workflow and make it ready for production go to the **Details** sub-tab. Change the name as it is showed in the below image by adding the name of the Architect at the end to avoid duplicates (e.g. `Create Volume WorkShop Architect1`). Also tick the **"Ready for Production:"** box. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Rename-Ready-Production.PNG" alt="WFA Operator's View"/>
</p>

## Step 4.6
Save the changes by clicking on **"SAVE"**.

## Step 4.7
To see the modifications before the workflow is executed, click on **Preview**. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Preview0.PNG" alt="WFA Operator's View"/>
</p>

In the **"Volume Size(GB)"** field there should be a drop-down with a list of sizes as it is showed below.  

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Preview.PNG" alt="WFA Operator's View"/>
</p>


## Step 4.8
Click on **Cancel** and logout from WFA.

## Step 5 Execute the Cloned Workflow.
Log back into WFA as Operator (e.g Operator1).  

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Logging-Operator.PNG" alt="Logging WFA as Operator"/>
</p>

## Step 5.1 
After logging back as Operator, check the **"No Category"** category. The cloned workflow should be there under the name of **"Create Volume WorkShop Architect1"** . 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Architect1.PNG" alt="WFA Operator's View"/>
</p>

## Step 5.2
Select "str9-nacho" from the **"Cluster"** drop-down, "AutomationX" SVM from the **"Storage Virtual Machine"** drop-down, "flexvol" from the **Extended Volume Style** drop-down and any size from the NEW "Volume Size (GB)" drop-down. Click Execute to run the workflow.

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Execute.PNG" alt="WFA Operator's View"/>
</p>

## Step 5.3
Finally check the volume was created using the PowerShell console with `Get-Ncvol -Vserver AutomationX` (e.g Automation4)

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-POSH-Get-NcVol-Clone.PNG" alt="WFA Operator's View"/>
</p>