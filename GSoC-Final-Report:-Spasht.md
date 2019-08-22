# GSoC Final Report: Spasht
## Integration of [ClearlyDefined](https://clearlydefined.io) in [FOSSOLOGY](https://www.fossology.org/)
**FOSSology** is an open-source license compliance software system and toolkit. As a toolkit, a user can run license, copyright and export control scans from the command line. Users files can be imported, stored and tracked in FOSSology for compliance workflow experience. License, Copyright, and export scanners are tools available in FOSSology to help with the user's compliance.

Fossology is added with different agents to perform these operations, like NOMOS, NINKA, COPYRIGHT, DECIDER, UNPACKING etc. These agents are used to act as a bridge between the database, Operations to be performed and UI.

**Spasht:** _Agent Spasht will be implemented in this project which will help us to fetch data from ClearlyDefined and Store it into FOSSology database._

**ClearlyDefined:** Clearly Defined is a collection metadata of licences, copyrights and the source codes. Clearly Defined clarifies data on open source components, and mostly focus over the open-source licence, source location and attribution parties. This helps in providing more information about what their obligations are and feel more confident in meeting them.
***
The project focuses on the development of an Agent (Spasht) using several steps. The working and development of Agent Spasht are divided into four major steps.

![major steps](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/s1.png)
***
#### Basic Details:
* [Wiki](https://github.com/vivekaindia/fossology/wiki/Google-Summer-of-Code-2019---Clearly-Defined-Integration)

#### According to the above steps, the workflow is categorised into four-step as:
* Selection of required revision in clearly defined.
* Creation of Agent Spasht.
* Database For Agent Spasht.
* Displaying the Copyright and License information.

### Selection of required Revision in Clearly Defined
Clearly Defined contains detailed data about different versions of the same tools. According to the Swagger API, we need to get the definition that can help us in selecting the desired revision over which our agent can work. The Swagger API is triggered by the guzzle HTTP request. This trigger to definition endpoint at clearly defined give us the list of definition for the tool that is being searched by the user. We Achieve our milestone by providing the search box for the tool to search.
#### /** Guzzle/HTTP Guzzle Client that connect with ClearlyDefined API */:
```php
$client = new Client([
// Base URI is used with relative requests
'base_uri' => 'https://api.clearlydefined.io/',
]);
```
#### Request definition from clearly-defined API
```php
      $res = $client->request('GET','definitions',[
          'query' => ['pattern' => $patternName]
        ]);
```
#### Check the response status
```php
      if($res->getStatusCode()==200)
      {
        // Takes a JSON encoded string and converts it into a PHP variable.
         $body = json_decode($res->getBody()->getContents());
         -----
      }
```

The revision selected by user needs to be updated into the spasht definitions table. Which then be passed to the Agent spasht to look for harvest endpoint for the revision.

### Agent spasht db schema:
#### Table "public.spasht"
![spasht db schema](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/spasht%20db%20schema.png)
#### Indexes:
```sql
"spasht_upload_fk_ukey" UNIQUE CONSTRAINT, btree (upload_fk)`
"spasht_upload_fk_idx" btree (upload_fk)
```
#### Foreign-key constraints:
```sql
"spasht_upload_fk_fkey" FOREIGN KEY (upload_fk) REFERENCES upload(upload_pk) ON DELETE CASCADE
```
### Creation of Agent Spasht
The Agent follows a specific path to complete it's work. It major work is to fetch harvest data of the revision stored in spasht db and then qurey through it, and hence store it into another db.
#### It performs the following function to achieve this milestone: 
1. Generating the Endpoint URL.
2. Qurey through the JSON response.
3. Store the data into license and Copyright_Spasht db.

#### 1. Generating the URL endpoint:


##### // uri to harvest section in the api:
```php
$uri = 'harvest/'.$type."/".$provider."/".$namespace."/".$name."/".$revision."/".$tool;
$res = $client->request('GET',$uri,[]);
```

#### 2. Query through the JSON response:
The JSON response received from endpoint carries a bunch of data from different tools. There might also be a possibility of getting the response from a different version of the same tool. Thus we need to query through to the latest version of the tool (ScanCode) for the agent spasht. The harvest data of each file is clubbed to contain details about each key file.
Major details required by Agent Spasht are **hashes, license and attribution**. These points contain data in ARRAY or Maps structure.

Thus we need to query through them to get the desired result.

#### JSON response format
```json
"scancode": {
    tool Version: {
      "described": {
        "releaseDate": string
      },
      "licensed": {
        "declared": string
      },
      "files": [
        {
          "path": string,
          "license": string,
          "attributions": [
            string
          ],
          "hashes": {
            "sha1": string
          }
        },
        ...]
      }
   }
```

#### 3. Store the data into License and Copyright_Spasht DB:
We are picking License and Attributions from the Clearly Defined endpoint and now we need to store it into the particular database tables. For License Fossology contains a prebuilt model to display licenses information recorded from the different tools like nomos etc. And these Licenses from different agents are distinguished by a small key as:
##### License Tags
![license tags](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/License_tags.PNG)