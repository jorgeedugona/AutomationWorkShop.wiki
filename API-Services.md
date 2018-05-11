# AUTOMATION WORKSHOP NetApp API Services
### Step 1. Accessing the swagger interface of API Services.
## Enter the below URL in the browser.  
**API Services URL:** `https://10.67.10.183:8443`

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Please%20Wait.PNG?raw=true" alt="Main Menu"/>
</p>

## Step 2. Find The SVM "AutomationX" in the Cluster "str9-nacho"
## Step 2.1 - First get the Key for the cluster using the GET method. Enter **"str9-nacho"** in the name field and press **"Try it out!"**.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Get-5-ontap-clusters.PNG?raw=true" alt="Main Menu"/>
</p>

## Output:

```
{
  "status": {
    "code": "SUCCESS"
  },
  "result": {
    "total_records": 1,
    "records": [
      {
        "version_generation": 9,
        "management_ip": "10.67.12.59",
        "status": "ok",
        "location": null,
        "is_metro_cluster": false,
        "time_zone_version": "2017c",
        "contact": null,
        "serial_number": "1-80-000011",
        "version": "NetApp Release 9.3: Thu Jan 04 10:56:26 UTC 2018",
        "metro_cluster_mode": null,
        "time_zone": "Etc/UTC",
        "version_minor": 0,
        "metro_cluster_configuration_state": null,
        "metro_cluster_partner_storage_system_key": null,
        "name": "str9-nacho",
        "time_zone_utc": "+0000",
        "version_major": 3,
        "key": "aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=cluster,uuid=aa5b3279-4ba0-11e7-a83b-00a0986217ed",
        "ha_configured": true
      }
    ]
  }
}
```
**Request URL:** \
`https://10.67.10.183:8443/api/5.0/ontap/clusters?name=str9-nacho` \
**Key of the "str9-nacho" cluster:** \
`aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=cluster,uuid=aa5b3279-4ba0-11e7-a83b-00a0986217ed` 

## Step 2.2 - List all SVMs in the str9-nacho Cluster using the GET method. Enter the **KEY** for **"str9-nacho"** in the key field and press **"Try it out!"**.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Get-5-ontap-storage-vms.PNG?raw=true" alt="Main Menu"/>
</p>

## Output:

```
{
  "status": {
    "code": "SUCCESS"
  },
  "result": {
    "total_records": 8,
    "records": [
      { ...
```
Question - How many SVM's are there on the **"str9-nacho"** Cluster?  In this case the answer is 8.

**Request URL:** \
`https://10.67.10.183:8443/api/5.0/ontap/clusters/aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dcluster%2Cuuid%3Daa5b3279-4ba0-11e7-a83b-00a0986217ed/storage-vms`

## Step 2.3 - Get the SVM key for the **AutomationX** SVM (Tip: use Ctrl+F)

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Get-5-ontap-clusters-key-storage-vms0.PNG?raw=true" alt="Main Menu"/>
</p>

## Example: 
**Key of the "Workshop_Automation" SVM:** \
`aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=vserver,uuid=41e37f43-4528-11e8-a103-00a0986217ed`


<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Get-5-ontap-clusters-key-storage-vms1.PNG?raw=true" alt="Main Menu"/>
</p>

## Step 2.4 - List all volumes in the "AutomationX" SVM using the GET method. Enter the **KEY** for **"AutomationX"** in the key field and press **"Try it out!"**.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Get-5-ontap-storage-vms-key-volumes.PNG?raw=true" alt="Main Menu"/>
</p>

## Example with "Workshop_Automation" SVM:
## Output:
```
{
  "status": {
    "code": "SUCCESS"
  },
  "result": {
    "total_records": 5,
    "records": [
      {
```
**Request URL:** \
`https://10.67.10.183:8443/api/5.0/ontap/volumes?storage_vm_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvserver%2Cuuid%3D41e37f43-4528-11e8-a103-00a0986217ed`

## Step 2.5 - List all aggregates on the **"str9-nacho"** Cluster using the GET method. Enter the **KEY** for **"str9-nacho"** in the key field and press **"Try it out!"**.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Get-5-ontap-clusters-key-aggregates.PNG?raw=true" alt="Main Menu"/>
</p>

## Output:
```
{
  "status": {
    "code": "SUCCESS"
  },
  "result": {
    "total_records": 4,
    "records": [
      {
```
**Request URL:** \
`https://10.67.10.183:8443/api/5.0/ontap/aggregates?cluster_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dcluster%2Cuuid%3Daa5b3279-4ba0-11e7-a83b-00a0986217ed`

## Question: 
How many aggregates are there on the str9-nacho Cluster? Answer - 4
And how many have FlashPool enabled? (Tip: Ctrl+F "is_composite") Answer - 1

## Step 2.6 Get the aggregate key for the FabricPool Aggregate using the GET method. Enter **"str9-nacho"** in the name field and press **"Try it out!"**.(Tip "is_composite=true")

## Output:
```
{
  "status": {
    "code": "SUCCESS"
  },
  "result": {
    "total_records": 1,
    "records": [
      {
        "snapshot_size_total": 0,
        "snaplock_type": "non_snaplock",
        "aggregate_type": "ssd",
        "state": "online",
        "raid_size": 24,
        "node_key": "aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=cluster_node,uuid=bec9997a-4b87-11e7-9592-00a0985f0c2a",
        "is_composite": true,
        "size_avail_percent": 91,
        "snapshot_size_used": 0,
        "object_store_key": "aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=object_store,uuid=4fec2dd3-2d27-11e8-ab8c-00a0986217ed",
        "volume_compression_space_savings": 163069190144,
        "name": "str9_nacho_2_SSD_1",
        "size_used_percent": 9,
        "size_total": 3464999215104,
        "is_snaplock": false,
        "mirror_status": "unmirrored",
        "key": "aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=aggregate,uuid=90e8d1c6-cf85-43b5-a1bc-0f000a0d21ca",
        "is_hybrid_enabled": false,
        "size_avail": 3143792115712,
        "cluster_key": "aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=cluster,uuid=aa5b3279-4ba0-11e7-a83b-00a0986217ed",
        "uses_shared_disks": true,
        "hybrid_cache_size_total": 0,
        "raid_status": "raid_dp, normal",
        "volume_dedupe_space_savings": 304258158592,
        "total_committed": 158502546898944,
        "block_type": "64_bit",
        "size_used": 321207099392,
        "raid_type": "raid_dp",
        "is_hybrid": false,
        "has_local_root": false,
        "snapshot_size_avail": 0,
        "has_partner_root": false,
        "total_reserved_space": 0
      }
    ]
  }
}
```
**Request URL:** \
`https://10.67.10.183:8443/api/5.0/ontap/aggregates?is_composite=true&cluster_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dcluster%2Cuuid%3Daa5b3279-4ba0-11e7-a83b-00a0986217ed`

**Key of the FabricPool Aggregate:** \
`aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=aggregate,uuid=90e8d1c6-cf85-43b5-a1bc-0f000a0d21ca`

## Step 3 - Create a volume using API-S.
## Step 3.1 - Create a volume called "Automation_API_VOL" in the "AutomationX" SVM on the FabricPool enabled aggregate, with the size of 20MB using the POST method. Use the below Example code as a reference, remember you need to use the **"storage_vm_key"** of your "AutomationX" SVM. Press **"Try it out!"** to execute.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Post-5-ontap-volumes.PNG?raw=true" alt="Main Menu"/>
</p>

**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/volumes`

Example: 
```
{
  "storage_vm_key": "aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=vserver,uuid=41e37f43-4528-11e8-a103-00a0986217ed",
  "aggregate_keys": ["aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=aggregate,uuid=90e8d1c6-cf85-43b5-a1bc-0f000a0d21ca"],
  "size": "20971520",
  "name": "Automation_API_VOL"
}
```

## Step 3.2 - Check your volume has been created and get the volume key using the GET method.(Tip. use the storage_vm_key and name). Press **"Try it out!"** to execute.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Get-5-ontap-volumes.PNG?raw=true" alt="Main Menu"/>
</p>
 
**Request URL:** `https://10.67.10.183:8443/api/5.0/ontap/volumes?storage_vm_key=aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvserver%2Cuuid%3D41e37f43-4528-11e8-a103-00a0986217ed`

## Step 4 Delete the Volume using API-S
## Step 4.1 Get your volume key from the previous step.
Example: 
**Key of the Volume:** \
`aa5b3279-4ba0-11e7-a83b-00a0986217ed:type=volume,uuid=b4c398ee-9045-494a-ae5e-4740bf7c4a8b`

## Step 4.2 Before the volume is deleted, it has be offline. Use the volume key and below example code in the body field. The PUT method is needed for this. Press **"Try it out!"** to execute.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Put-5-ontap-volumes.PNG?raw=true" alt="Main Menu"/>
</p>

```
{
  "state": "offline"
}
```

**Request URL:** \
`https://10.67.10.183:8443/api/5.0/ontap/volumes/aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvolume%2Cuuid%3Db4c398ee-9045-494a-ae5e-4740bf7c4a8b`

## Step 4.2 Delete volume with the DELETE method. Use the volume key and press **"Try it out!"**.

<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AutomationWorkShop/blob/master/Images/API-S/API-S-Delete-5-ontap-volumes.PNG?raw=true" alt="Main Menu"/>
</p>

**Request URL:** \
`https://10.67.10.183:8443/api/5.0/ontap/volumes/aa5b3279-4ba0-11e7-a83b-00a0986217ed%3Atype%3Dvolume%2Cuuid%3Db4c398ee-9045-494a-ae5e-4740bf7c4a8b`

