Workflow Automation (WFA)

## Step 1. 
Logging into WFA as Operator, Enter the below URL in the browser.  
**WFA Services URL:** `https://str9-wfa4.stratus9.co.uk`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Logging.PNG" alt="Logging into WFA"/>
</p>

## Step 1.2 
Enter the username and password for OperatorX (e.g Operator1) 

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
Check the volume was created using the PowerShell console:

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-POSH-Get-NcVol.PNG" alt="WFA Operator's View"/>
</p>

## Step 3
Clone an existing Workflow.
## Step 3.1
Logout from WFA and Log back in as an Architect (e.g. Architect1)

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
A new cloned workflow will be created with the suffix **"-Copy(1)"**

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-View.PNG" alt="WFA Operator's View"/>
</p>


## Step 4
Improve the cloned workflow. 
## Step 4.1
Click on the **User Inputs** sub tab and double click on the **VolumeSizeInGB** variable. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Inputs-View.PNG" alt="WFA Operator's View"/>
</p>

## Step 4.2
The below window will appear, Click on the **Type** drop-down and select the enum option. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Variable-View.PNG" alt="WFA Operator's View"/>
</p>

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Enum.PNG" alt="WFA Operator's View"/>
</p>


## Step After logging back as Operator, check the "No Category" category. You should find your cloned workflow with the modifications. 

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Architect1.PNG" alt="WFA Operator's View"/>
</p>





## Step 6

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Inputs-View.PNG" alt="WFA Operator's View"/>
</p>


## Step 7

<br />
<p align="center">
<img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/WFA/WFA-Clone-Create-Cluster-Data-Ontap-Volume-Workflow-Variable-View.PNG" alt="WFA Operator's View"/>
</p>


## Step 5

## Step 6

## Step 7

## Step 5

## Step 6

## Step 7

## Step 5

## Step 6

## Step 7