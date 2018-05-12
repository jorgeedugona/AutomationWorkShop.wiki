# **Task 1 Setup Environment**
This task deploys the workshop environment:

1. Creates users.  
2. Creates groups.  
3. Updates and installs packages.  
4. Pushes configuration files and modules.  

### Step 1. 
SSH into the Ansible controller server and `cd /home/Automation/Deployment`

### Step 2. 
Clone the repository with the command `git clone https://github.com/jorgeedugona/AutomationWorkShop.git` 

### Step 3. 
Access the playbook folder with `cd Deployment/AutomationWorkShop/Ansible-Code/` command.

### Step 2. 
Copy the SSH key of target server with the command `ssh-copy-id root@10.67.12.233`, you will be prompted to enter the root password of the target server.

### Step 3. 
Run the playbook called main.yml with the command `sudo ansible-playbook main.yml -i inventory -k`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-deployment-playbook.PNG?raw=true" alt="Main Menu"/>
</p>

# **Task 2 Creating and Mounting a NFS volume**  

### Step 1. 
ssh into **10.67.12.233** as **AutomationX** user using Putty from the Windows host.  

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-Putty.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 2. 
Run the `ls` command to see files in the directory.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-ls-playbooks.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 3. 
Access the playbook folder with `cd playbooks/` command.

### Step 4. 
Run the `ls` command to see the files in the directory.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-ls-NFS-Mount-Variable.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 5. 
Modidy the variable.yml file with `sudo nano variable.yml` command. Enter the `Volume_Name: ` parameter and the NFS LIF of your **AutomationX** SVM.
### Example:
### In this example the name of the Volume is **AutomationX** and the NFS LIF is **10.67.12.19**

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-sudo-nano-variableyml.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 6. 
To save the new changes, press (Ctrl+x) and Enter. 

### Step 7. 
Run the playbook called NFS_Mount with the command `sudo ansible-playbook NFS_Mount`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-NFS-Mount-playbook.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 8. 
Run the `ls` command to see the new directory created.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-ls-new-directory.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 9. 
Run the `df` command to see that the NFS volume has been mounted successfully.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-df.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 10. 
Access the `NFS_DIR_*` folder with `cd NFS_DIR_AutomationX` command. Use the `ls -la` command to see the hidden snapshots folder (e.g NFS_DIR_AutomationX is the name of the folder in this example). 

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/Ansible/Ansible-ls-la-NFS-Directory.PNG?raw=true" alt="Main Menu"/>
</p>

### Step 11. 
If you want to create another NFS Mount repeat from step 8 with different volume name.  
