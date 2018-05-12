# **Task 1 Setup Environment**

## Step 1. `cd /home/Automation/TestDeployment`

## Step 2. `ssh-copy-id root@10.67.12.233`
Enter the root password for the target host.

## Step 3. Run the playbook called main.yml with the command `sudo ansible-playbook main.yml -i inventory -k`

# **Task 2 Creating and Mounting a NFS volume**  

## Step 1. ssh into 10.67.12.233 as AutomationX user.  

## Step 5. run the `ls` command to see files in the directory

<Image>

## Step 6. `cd playbooks/`

## Step 7. run the `ls` command to see the files in the directory

<Image>

## Step 8. Modidy the variable.yml file with `sudo nano variable.yml` command. Enter the `Volume_Name: ` parameter and the NFS lif of your AutomationX SVM.
Example:
In this example the name of the Volume is **AutomationX** and the NFS LIF is **10.67.12.19**

<Image>

## Step 9. To save the changes, press (Ctrl+x) and Enter. 

## Step 10. Run the playbook called NFS_Mount with the command `sudo ansible-playbook NFS_Mount`

## Step 11. run the `ls` command to see the new directory created.

## Step 12. 

## Step 11. ``
