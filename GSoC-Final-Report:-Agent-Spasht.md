# GSoC Final Report: Spasht
<details>
<summary>Table of content</summary>

**1.** [Integration of ClearlyDefined in Fossology](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#integration-of-clearlydefined-in-fossology)
* [Basic Details](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#basic-details)
* [Procedure](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#according-to-the-above-steps-the-workflow-is-categorised-into-four-step-as)

**2.** [Selection of required Revision in Clearly Defined](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#selection-of-required-revision-in-clearly-defined)
* [Guzzle/HTTP Guzzle Client that connect with ClearlyDefined API](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#-guzzlehttp-guzzle-client-that-connect-with-clearlydefined-api-)
* [Request definition from clearly-defined API](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#request-definition-from-clearly-defined-api)
* [Check the response status](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#check-the-response-status)
* [Agent spasht db schema](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#agent-spasht-db-schema)

**3.** [Creation of Agent Spasht](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#creation-of-agent-spasht)
* [Generating the URL endpoint](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#1-generating-the-url-endpoint)
* [Query through the JSON response](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#2-query-through-the-json-response)
* [Store the data into License and Copyright_Spasht DB](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#3-store-the-data-into-license-and-copyright_spasht-db)

**4.** [Database For Agent Spasht](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#database-for-agent-spasht)
* [Spasht Table](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#1-spasht-table)
* [Copyright_spasht Table](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#2-copyright_spasht-table)

**5.** [Displaying Copyright and License information](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Spasht#displaying-copyright-and-license-information)
* [License table](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#license-table)
* [Copyright Table](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#copyright-table)

**6.** [WorkFlow](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#workflow)
* [Developing the UI for Agent Spasht (Prototype)](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#1-developing-the-ui-for-agent-spasht-prototype)
* [Developing the Backend for Agent Spasht (Prototype)](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#2-developing-the-backend-for-agent-spasht-prototype)
* [Improve the Agent and display the desired Result](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#3-improve-the-agent-and-display-the-desired-result)

**7.** [Views](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#views)

**8.** [Additional Contribution](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#additional-contribution)

**9.** [Conclusion](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#conclusion)

**10.** [Future Work](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#future-work)

**11.** [What did I learn from Google Summer Of Code](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#what-did-i-learn-from-google-summer-of-code)

**12.** [Connections through Google Summer of Code](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht#connections-through-google-summer-of-code)
</details>

***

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
    "tool Version": {
      "described": {
        "releaseDate": "string"
      },
      "licensed": {
        "declared": "string"
      },
      "files": [
        {
          "path": "string",
          "license": "string",
          "attributions": [
            "string"
          ],
          "hashes": {
            "sha1": "string"
          }
        },
        "..."]
      }
   }
```

#### 3. Store the data into License and Copyright_Spasht DB:
We are picking License and Attributions from the Clearly Defined endpoint and now we need to store it into the particular database tables. 

#### For License 
Fossology contains a prebuilt model to display licenses information recorded from the different tools like nomos etc. 
The License for all the agents is inserted into database table **license_file**. Each license inserted contains information like file id, agent id and licenses.

#### For copyright
we create a new table in the database named **copyright_spasht** as: 

```db
                                         Table "public.copyright_spasht"
          Column           |     Type      | Collation | Nullable |                   Default
---------------------------+---------------+-----------+----------+----------------------------------------------
 copyright_spasht_pk       | bigint        |           | not null | nextval('copyright_spasht_pk_seq'::regclass)
 pfile_fk                  | bigint        |           | not null |
 description               | text          |           |          |
 textfinding               | text          |           |          |
 hash                      | character(64) |           |          |
 comment                   | text          |           |          |
 is_enabled                | boolean       |           |          | true
 clearing_decision_type_fk | bigint        |           | not null |
 agent_fk                  | bigint        |           | not null |
```

##### Indexes:
```db
    "copyright_spasht_pkey" PRIMARY KEY, btree (copyright_spasht_pk)
    "copyright_spasht_agent_fk_idx" btree (agent_fk)
    "copyright_spasht_pfile_fk_index" btree (pfile_fk)
    "copyright_spasht_pfile_hash_index" btree (hash, pfile_fk)
``` 
##### Foreign-key constraints:
```db
    "copyright_spasht_agent_fk_fkey" FOREIGN KEY (agent_fk) REFERENCES agent(agent_pk) ON DELETE CASCADE
    "copyright_spasht_pfile_fk_fkey" FOREIGN KEY (pfile_fk) REFERENCES pfile(pfile_pk) ON DELETE CASCADE
```
The above copyright table works exactly same as the [Copyright Agent](http://archive15.fossology.org/projects/fossology/wiki/Copyright) table we push the Agent Spasht Copyright data into this table.

### Database For Agent Spasht.
Agent Spasht contains two major newly defined table Spasht and Copyright_Spasht, apparently, the Agent Spasht also use one more table license_files.
All three tables store some specific information which gives a flow to the complete agent.

#### 1. Spasht Table
This table is the major part to start the agent as it contains the definition for the endpoint we want to look into.
Clearly Defined contains information about the different revision of the same content, the revision on which agent spasht will perform its operation must be selected, therefore this selected revision is saved into spasht with few other details.

The schema for this table is [shown above](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report%3A-Agent-Spasht/_edit#table-publicspasht).

#### 2. Copyright_spasht Table
This table contains all the attribution data from clearly defined which is the same as agent copyright table.
The schema of the table is [shown above](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report:-Agent-Spasht#for-copyright)

### Displaying Copyright and License information.
To display the results we consider two separate tables for License and Copyright information from Agent Spasht.

##### License table
The Licenses are displayed in the same table with other agents license and these Licenses from different agents are distinguished by a small key as:
##### License Tags
![license tags](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/License_tags.PNG)

For Agent Spasht we update the license tag with new tag **"Sp"** for License identification from Agent Spasht.

##### Copyright Table
To display copyright information we update the spasht agent UI with 3 different tabs.
1. Configuration - Holds the definition search section for Agen Spasht.
2. Licenses      - Holds the new License table for Agent Spasht (WIP)
3. Copyright     - Holds the Copyright table for Agent Spasht.

This copyright table displays information in the tree structure. And the table also contains the upload tree structure through which the user can query the data easily.

![Spasht Copyright](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/spasht_copyright.PNG)

***

## WorkFlow:
According to the GSoC proposal, my work is divided into three parts.
1. Developing the UI for Agent Spasht (Prototype)
2. Developing the Backend for Agent Spasht (Prototype)
3. Improve the Agent and display the desired Result.

### 1. Developing the UI for Agent Spasht (Prototype)
I have worked upon the UI for Agent Spasht before my first evaluation period. Since in Clearly Defined we need to select the tool as well as revision to get its information. Therefore I had to make an option to select o search for tools and send an API request to fetch the definitions for the tool and list all the revisions of that tool available in clearly defined.
To start with the development we have performed the following tasks:
* Updated the Agent in `src/makefile`
* Register the Agent menu in `ui-spasht.php`
```php
/**
   * \brief Customize submenus.
   */
  function RegisterMenus()
  {
    // For all other menus, permit coming back here.
    $URI = $this->Name . Traceback_parm_keep(array("show","format","page","upload","item"));
    $Item = GetParm("item",PARM_INTEGER);
    $Upload = GetParm("upload",PARM_INTEGER);
    if (!empty($Item) && !empty($Upload))
    {
      if (GetParm("mod",PARM_STRING) == $this->Name)
      {
        menu_insert("Browse::Spasht",10);
        menu_insert("Browse::[BREAK]",100);
      }
      else
      {
        $text = _("View in ClearlyDefined");
        menu_insert("Browse::Spasht",10,$URI,$text);
      }
    }
  } // RegisterMenus()
```
* Write Makefile for `spasht/Makefile` `spasht/UI/Makefile` spasht/agent/Makefile`
* Develop the UI template in twig `src/spasht/ui/template/agent_spasht.html.twig`
* Update the `www/ui/core-schema.dat` for spasht table to store the selected revision for the particular upload.
* Update the UI with Advance search feature with new `template` and a checkbox to `render the template`.
* Added section for show details in the search definitions list to learn more details before selecting the revision for agent spasht.

**Results:**

**UI**
![Spasht Config](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/config%20spasht.PNG)

***

![spasht show details config](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/spasht%20show%20details%20config.PNG)

**Database**
```db
 spasht_pk | upload_fk | spasht_name | spasht_namespace |             spasht_revision              | spasht_type | spasht_provider
-----------+-----------+-------------+------------------+------------------------------------------+-------------+-----------------
         2 |         2 | fossology   | fossology        | 06b794fd37732e483f82994f7a30fe07f3511c4a | git         | github
(1 row)
```

**Commits:** 
* [#139b5b9](https://github.com/vivekaindia/fossology/commit/139b5b9336a773307560c8dce95dd87861ddcabb)
* [#04dba57](https://github.com/vivekaindia/fossology/commit/04dba57a694d68dc6b3d6bee66fe651f361af42d)
* [#8e94dc7](https://github.com/vivekaindia/fossology/commit/8e94dc7a85e71d440ee6980287cc516cdf306410)
* [#4dddb6e](https://github.com/vivekaindia/fossology/commit/4dddb6e1839217c7709c43dfac3736dbf72d)
* [0346bac](https://github.com/vivekaindia/fossology/commit/0346bace4c80c0c9e880a86d499ad2e4ae26b81f)

**Important PR:**
* [#1450](https://github.com/fossology/fossology/pull/1450)
* [#1448](https://github.com/fossology/fossology/pull/1448)
* [#1451](https://github.com/fossology/fossology/pull/1451)

### 2. Developing the Backend for Agent Spasht (Prototype)
I have worked upon the backend for Agent Spasht before my second evaluation period. When Agent Spasht is scheduled it needs to fetch data from the harvest endpoint of the particular revision and store them into.

To start with the development we have performed the following tasks:
* Update the `www/ui/core-schema.dat` of fossology and to store the results from Clearly Defined.
* Update the ars for Agent Spasht in `www/ui/core-schema.dat`
```sql
  $Schema["INHERITS"]["spasht_ars"] = "ars_master";
```
* Generate the `SpashtAgent.php` file to start working with the agent.
* Get the parameters from the `spasht table` and then generate the required URL.
* Make the `GUZZLE HTTP` request to the endpoint.
* Seperae the required JSON reponse and get the license and attribution data.
* Update the License data to `license_file` table with agent id.
* Update `www/ui/async/AjaxExplorer.php` `www/ui/async/AjaxFileBrowser.php` `www/ui/template/browse_file.js.twig` `www/ui/template/file-browse.js.twig` `www/ui/template/ui-browse-license_file-list.js.twig` `www/ui/ui-browse-license.php` `www/ui/ui-license-list-files.php` with new license identifier named `Sp` for Agent spasht.

**Results:**

**UI**
![License ui 1](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/license%20ui.PNG)
***
![license ui 2](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/license%20ui2.PNG)
***
![license ui 3](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/license%20ui3.PNG)

**Database**
```db
 fl_pk | rf_fk | agent_fk | rf_match_pct |           rf_timestamp           | pfile_fk | server_fk | fl_ref_start_byte | fl_ref_end_byte | fl_start_byte | fl_end_byte
-------+-------+----------+--------------+----------------------------------+----------+-----------+-------------------+-----------------+---------------+-------------
  6023 |   317 |       18 |              | 2019-07-26 19:07:37.751582+05:30 |     6094 |         1 |                   |                 |               |
  6024 |   317 |       18 |              | 2019-07-26 19:07:37.762639+05:30 |     6052 |         1 |                   |                 |               |
  6025 |   348 |       18 |              | 2019-07-26 19:07:37.764219+05:30 |     6052 |         1 |                   |                 |               |
  6026 |   317 |       18 |              | 2019-07-26 19:07:37.767112+05:30 |     6047 |         1 |                   |                 |               |
  6027 |   348 |       18 |              | 2019-07-26 19:07:37.768514+05:30 |     6047 |         1 |                   |                 |               |
  6028 |   311 |       18 |              | 2019-07-26 19:07:37.769613+05:30 |     6047 |         1 |                   |                 |               |
  6029 |   311 |       18 |              | 2019-07-26 19:07:37.770698+05:30 |     6047 |         1 |                   |                 |               |
  6030 |     3 |       18 |              | 2019-07-26 19:07:37.771705+05:30 |     6047 |         1 |                   |                 |               |
  6031 |   317 |       18 |              | 2019-07-26 19:07:37.773167+05:30 |     5996 |         1 |                   |                 |               |
  6032 |   348 |       18 |              | 2019-07-26 19:07:37.774559+05:30 |     5996 |         1 |                   |                 |               |
```
**The List goes for all the files in revision**

**Commits:**
* [#223730e](https://github.com/vivekaindia/fossology/commit/223730e370c713c31e9959d3c6a0462b8e70e0d3)
* [#c9b4d7f](https://github.com/vivekaindia/fossology/commit/c9b4d7f8e608d69f41cde7920d9f309e38ce52ff)

**Important PR:**
* [#1452](https://github.com/fossology/fossology/pull/1452)

### 3. Improve the Agent and display the desired Result.
I have worked on this module before my third evaluation. In this module, we came across the problem for the UI, and we have decided to add a few more features like tabs in Agent Spasht to show different sections in Agent Spasht. Therefore the tabs are introduced in the section are Configure, License and Copyright [more details](https://github.com/vivekaindia/fossology/wiki/GSoC-Final-Report:-Agent-Spasht#copyright-table).
And then I had to introduce a new copyright table in copyright tab to display copyright data from Agent Spasht.

To start with the development we have performed the following tasks:
* Introduced new tabs template `agent_spasht_ui_tabs.html.twig`.
* Added `copyright_spasht` table in DB.
```db
 copyright_spasht_pk | pfile_fk | description |                                                                                                      textfinding                                                                                                      |                               hash                               | comment | is_enabled | clearing_decision_type_fk | agent_fk
---------------------+----------+-------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------------------------------------------------------+---------+------------+---------------------------+----------
                   2 |     6112 |             | No_Copyright_Found                                                                                                                                                                                                    | 7bbb151858a9e2dcbd8465863529e4f622a27682ac2f0b249a37f7bf6a5ceb11 |         | t          |                         0 |       18
                   3 |     6111 |             | No_Copyright_Found                                                                                                                                                                                                    | 7bbb151858a9e2dcbd8465863529e4f622a27682ac2f0b249a37f7bf6a5ceb11 |         | t          |                         0 |       18
```
The list of file continues for the number of copyright found.

* Added tree file list in `ui-spasht.php`
* Added sticky of tabs to tree file listing.
```js
$( function() {
    var spashtTabCookie = 'stickySpashtTab';
      $('#spashtTabs').tabs({
        active: ($.cookie(spashtTabCookie) || 0),
        activate: function(e, ui){
          // Get active tab index and update cookie
          var idString = $(e.currentTarget).attr('id');
          idString = parseInt(idString.slice(-1)) - 1;
          $.cookie(spashtTabCookie, idString);
        }
      });
    });
```
* Added Ajax to perform following query operation in `copyright_spasht` table.
1. Select `count` for each `copyright` in `copyright_spasht` in the following item parameter of `file listing`
2. Make a row for copyright table fetch `count`, `copyright`, `activated` and `selected` coloumns in UI table.
3. Add `data tables` to make copyright table.

```php
new JsonResponse(array(
            'sEcho' => intval($_GET['sEcho']),
            'aaData' => $aaData,
            'iTotalRecords' => $iTotalRecords,
            'iTotalDisplayRecords' => $iTotalDisplayRecords
        )
```

* Render each Row from Ajax in the table.

```php
foreach ($rows as $row)
      {
        $aaData [] = $this->fillTableRow($row, $item, $upload, $agent_pk, $type, $listPage, $filter, $activated, $rw);
      }
```

**Results:**

**UI**
![spasht copyright](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/spasht_copyright.PNG)

**Commits:**
* [#3f08264](https://github.com/vivekaindia/fossology/commit/3f082647439f9e2ef3f8267deab01eb3b5c34b53)
* [#18a1358](https://github.com/vivekaindia/fossology/commit/18a1358dff70ab10b18fbc7eff41e8b1bf787e4e)
* [#f5e1c77](https://github.com/vivekaindia/fossology/commit/f5e1c77be58467fb12dca3dc431cafb689120e70)

**Important PR:**
* [#1453](https://github.com/fossology/fossology/pull/1453)

***

## Views

### Add Spasht Agent

![schedule agent spasht](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/spasht%20analysis.PNG)

### Agent spasht jobs

![spasht jobs](https://github.com/vivekaindia/GSoC-final-report-content/blob/master/jobs.PNG)

## Additional Contribution
Apart from the above deliverables I have also contributed to other UI issues.

**Commit:** [#fixed issue](https://github.com/vivekaindia/fossology/commit/ad9c6d7bcaedaa992f4e2b9b1da10c781094e493)

**PR:**     [#1347](https://github.com/fossology/fossology/pull/1357)

## Conclusion

Tasks Accomplished:

| Task                                       | Planned  | Completed  |
| -----------------------------------------: | -------: | ---------: |
| Making Search box for definitions          | yes      | yes        |
| Access the definitions endpoint            | yes      | yes        |
| List the definitions                       | yes      | yes        |
| Show more details about definitions        | yes      | yes        |
| Store definition in table                  | yes      | yes        |
| Schedule agent to get harvest response     | yes      | yes        |
| Separate license and reform them           | no       | yes        |
| Store license in license_file table        | yes      | yes        |
| Add spasht identifier "Sp" to license table | yes      | yes        |
| Add Tabs to Spasht UI                      | no       | yes        |
| Add File Listing tree                      | yes      | yes        |
| Make Copyright table in Spasht UI          | yes      | yes        |
| Update copyright spasht DB table           | yes      | yes        |
| Update table to display copyrights         | yes      | yes        |

## Future Work
Under the GSoC period, I have made the Agent Spasht which get the data from clearly-defined from specific tool `ScanCode` But clearly-defined has a collection of data available from different tools. We can extend the project to set an option for tool section in Agent Spasht.
Clearly Defined also have curation data available for few OSS, We can also extend the project to contribute back to Clearly Defined with Curation data. And automating the process of curation data in clearly defined will be much helpful.

## What did I learn from Google Summer Of Code 
GSoC was a great exposure of technology and Open Source community to me. My mentors are cool and vibrant in sharing knowledge, they have not only taught me about the project but also about other Open Source Community. 

**List of things learned from the project:**
* Learned the working of multiplier architecture.
* Learned the use of Git.
* Learned using terminals.
* Understood the working of fossology.
* Learned PHP, Twig and Jquery.
* Learned Using PostgreSQL.
* Understood the Use of GUZZLE.
* Got an experience of how to work with API's.

## Connections through Google Summer of Code
GSoC was also a great opportunity for me to connect with other developers and other Open Source Community. During Fossology project I have got the chance to make the connection with Clearly Defined Open Source Community and Community bridge A place for Open Source Community.