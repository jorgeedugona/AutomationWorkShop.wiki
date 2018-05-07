AUTOMATION WORKSHOP NetApp API Services
## 1. Accessing the swagger interface of API Services.
## Enter the IP address in the 
**API Services URL:** `https://10.67.10.183:8443`


## 2. Find The SVM "AutomationX" in the Cluster "str9-nacho"
## 2.1 - Get Key for the cluster by entering **"str9-nacho"** in the name field and pressing tryout.  

**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/clusters?name=str9-nacho`

**Key of the "str9-nacho" cluster:** `aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=cluster,uuid=aa5b3279-4ba0-11e7-a83b-00a0986217ed`

## Step 3 - List all SVMs in the Nacho Cluster

**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/clusters/aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dcluster%2Cuuid%3Daa5b3279-4ba0-11e7-a83b-00a0986217ed/storage-vms`

Question - How many SVM's are there on the **"str9-nacho"** Cluster?  Answer - 8

## Step 4 - Get the SVM key for the Workshop_Automation SVM 
`aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=vserver,uuid=41e37f43-4528-11e8-a103-00a0986217ed`

Step 5 - List all volumes in the "Workshop_Automation" SVM - 

**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/volumes?storage_vm_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvserver%2Cuuid%3D41e37f43-4528-11e8-a103-00a0986217ed`

Step 6 - List all aggregates on the Nacho Cluster 

**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/aggregates?cluster_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dcluster%2Cuuid%3Daa5b3279-4ba0-11e7-a83b-00a0986217ed`

Question - How many aggregates are there on the Nacho Cluster? And how many have FlashPool enabled? Answer - 4 and 1.

**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/aggregates?is_composite=true&cluster_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dcluster%2Cuuid%3Daa5b3279-4ba0-11e7-a83b-00a0986217ed`

Step 7 - Get the aggregate key for the FabricPool Aggregate 
`aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=aggregate,uuid=90e8d1c6-cf85-43b5-a1bc-0f000a0d21ca`


Step 8 - Create a volume called "Pablo#1" in the "Workshop Automation SVM" on the FabricPool enabled aggregate, with the size of 20MB.


**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/volumes`

```
{
  "storage_vm_key": "aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=vserver,uuid=41e37f43-4528-11e8-a103-00a0986217ed",
  "aggregate_key": ["aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=aggregate,uuid=90e8d1c6-cf85-43b5-a1bc-0f000a0d21ca"],
  "size": "20971520"
  "name": "Pablo1"

}
```

Step 9 - Check your volume is there - 
**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/volumes?storage_vm_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvserver%2Cuuid%3D41e37f43-4528-11e8-a103-00a0986217ed`

Step 10 - Get your volume key - 
`aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=volume,uuid=b4c398ee-9045-494a-ae5e-4740bf7c4a8b`

Step 11 - Delete your volume

First Modify it to take it offline - 

**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/volumes`

`https://10.67.10.183:8443/api/5.0/ontap/volumes/aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvolume%2Cuuid%3Db4c398ee-9045-494a-ae5e-4740bf7c4a8b`

```
{
  "state": "offline"
}
```

Then delete volume

`https://10.67.10.183:8443/api/5.0/ontap/volumes/aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvolume%2Cuuid%3Db4c398ee-9045-494a-ae5e-4740bf7c4a8b`