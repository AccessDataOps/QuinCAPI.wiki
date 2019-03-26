## Description
This is for Version 2 of the Rest API in Quin-C Service for the April 2019 release. This is intended as a brief overview of the functions tested in the API and do not reflect all the functionality available.

## Architecture
This API is mature and has been used to serve up the Websites of Quin-C and our Legacy product lines. This effort is exposing internal calls that allow users to make some of the same calls to our application that the web products do.

## License
You need a sub-license for "Quin-C API" on your Enterprise License, this is similar to the way Belkasoft is licensed. The API access is not free with an Enterprise license and will need to be purchased and added to the user’s license.
Prerequisites

### What you need:
* This document
* Version 7.1 Installed along with the Quin-C service
* Site Server Installed as a Windows Service with access to shares
* The Swagger documentation: http://[MachineName]:4443/swagger/ui/index#/
* Set of Example Python Scripts
* Create an API key inside Enterprise and give appropriate permissions.

### Calls validated by Accessdata on V2:
* Agent Collection 
* File System Filter - Search on disk to pull back specific paths, i.e. user profiles
* Memory Acquisition
* Full Disk Acquisition
* Software Inventory
* Volatile Data (Running Processes, …)
* Remediation

### 2 main types of Agent collections:
* CollectOnAgent - This will collect and create the AD1 on the agent until complete then transfer to the responsive path, regardless if connection is established.
* AgentCollectionJob - This will collect and create the AD1 on SiteServer responsive path then transfer to the responsive path.

### Share Collection
* Collect from any share that the service account on Site Server has access to. The share will be auto created during this call and can be reviewed and associated to a custodian within Quin-C.
* Create Case - Create case automatically with case name only.
* Import Volatile
* Add Evidence
* ParseJson
* ToJson

### Installation requirements
* This API is meant for Enterprise 7.1. The installer for 7.1 will include Quin-C running in a UI less state, NO Quin-C will be enabled without purchase of a separate Quin-C License. The API is also a separate additional cost.
* The installer will install Enterprise and Quin-C.
* To perform agent collections you will need to add your private cert path to the Quin-C Configuration file:
* C:\Program Files\AccessData\QuinC\ADG.WeblabSelfHost.exe.config
* Update Certificate Path with your private certificate
* Separate install with Site Server (standard ediscovery install)
* To perform share collections you will need to change the service account for site server to an account that has access to the desired share.

## Swagger
* When you launch swagger (http://[MachineName]:4443/swagger/ui/index#/) on a working system you will see all V1 and V2 API calls. We focus on EnterpriseAPI features below.
[[https://github.com/AccessDataOps/EnterpriseAPI/blob/master/Images/EnterpriseApi_Swagger.png]]

Clicking on one of the calls will reveal the options and examples for that call. I clicked CreateCase below and you will see all the options available for the createcase call. Not all are required for the case to be created.
[[https://github.com/AccessDataOps/EnterpriseAPI/blob/master/Images/CreateCase_Swagger.png]]
 

Python Example:
> Example Python script to create a case
> import requests
> import base64
> import json

> casename = "TestOneX"
> casepath = "\\\\ServerName\\case"
> responsivepath = "\\\\ServerName\\case\\responsive"

> headers = {'EnterpriseApiKey': 'b4cfe8e6-3ee9-4663-8e84-000000000000'}
> createcase = {"Name": casename, "ProcessingMode":2,"FTKCaseFolderPath": casepath,"ResponsiveFilePath": responsivepath}
> resp = requests.post('http://[ServerName]:4443/api/v2/enterpriseapi/createcase',createcase,headers=headers)
> print(resp)
> print(resp.content)

In createcase string above is where you can add the description to the case creation, for example here:
> createcase = {"Name": casename, "ProcessingMode":2,"FTKCaseFolderPath": casepath,"ResponsiveFilePath": responsivepath, “Description”:”This is an example case”}

Visit our EnterpriseAPI git repository for the latest Python code: https://github.com/AccessDataOps/EnterpriseAPI


## Creating an API Key in Enterprise 7.1

* Users with the API license added to their license will have the ability to generate an API Key to access to ensure proper permissions are gathered prior to running the job.
* The Keys are associated to users who have permissions, roles and access to machines within Enterprise.
* In the Tools menu click “Access API Key…”

[[https://github.com/AccessDataOps/EnterpriseAPI/blob/master/Images/EnterpriseAPI_Key.jpg]]
* This will launch a dialogue where users will be listed, you can generate an API key. This will not be displayed again, if you lose it, delete and generate a new one.

[[https://github.com/AccessDataOps/EnterpriseAPI/blob/master/Images/EnterpriseAPI_Key2.jpg]]
 

## API Package
* Licensing
* Service Hours - Integration help and support
* Training - Walk through integration with Demisto

