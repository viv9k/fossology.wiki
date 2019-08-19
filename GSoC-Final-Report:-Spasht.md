# GSoC Final Report: Spasht
## Integration of [ClearlyDefined](https://clearlydefined.io) in [FOSSOLOGY](https://www.fossology.org/)
**FOSSology** is an open-source license compliance software system and toolkit. As a toolkit, a user can run license, copyright and export control scans from the command line. Users files can be imported, stored and tracked in FOSSology for compliance workflow experience. License, Copyright, and export scanners are tools available in FOSSology to help with the user's compliance.

Fossology is added with different to perform these operations, like NOMOS, NINKA, COPYRIGHT, DECIDER, UNPACKING etc. These agents are used to act as a bridge between the database, Operations to be performed and UI.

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