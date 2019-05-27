GSoC 2019 Proposal
Spasht Agent
Personal Information
Name: Vivek Kumar
College: Sathyabama Institute of Science and Technology
Course and Branch: B.E. and Computer Science and Engineering
Contact: +91 8677965757
Email: vvksindia@gmail.com
Programming Experience and projects
Amazon Alexa Assistant Skill – Mini Voice Game: Made a small game for Amazon Assistant – Alexa. And published it to US and INDIA Store of Amazon. The project uses various cloud functions and services and manages user data over a NoSQL database (Dynamodb) at basic entries. Link: https://goo.gl/CSUYRQ
Development System
Coding Languages: JavaScript, Kotlin, C/C++, Java, HTML.
Tools: Android Studio, Xamarin Studio, Voice Interaction Model.
Working of Fossology
FOSSology is an open source licence compliance software. FOSSology is used to extract the licences, copyrights and export control scans, using various agents developed into it. It helps OSS in the clearing by allowing users to focus on different types of information needed for clearance.
The FOSSology communicates various agents with the help of scheduler which queues the agents as per the request from the user.
Abstract:
Clearly Defined is a collection metadata of licences, copyrights and the source codes. Clearly Defined clarifies data on open source components, and mostly focus over the open source licence, source location and attribution parties. This helps in providing more information about what their obligations are and feel more confident in meeting them.

The project aim is to connect the Clearly Defined REST API and query through the metadata provided by Clearly Defined. This will help in importing the data and reducing the manual clearing task for users. Moreover, the FOSSology can lead to contribute to clearly defined by providing new license metadata and helping the community.

Architecture diagram
Why this project is important?
The main purpose of this integration is to fetch more information already curated by various users and give the FOSSology user a confidence of how the project is licensed to properly comply with the terms of this license. This project will also help the community by allowing FOSSology users to contribute back to Clearly Defined with their efforts easily.
Sequence diagram

Milestones and the implementations
Prototype
Coding
Testing
Integration
Improving

In detail
When the user uploads the license file to the FOSSology it sends the upload file id to the Spasht Agent. The agent then requests the Clearly Defined REST API to get the metadata for the file. Once the metadata data is found the agent is acknowledged by the metadata, this metadata is queried and filtered by the agent and the sent back to FOSSology. FOSSology then stores this data into the database.

PROPOSAL TIMELINE:

Pre-GSoC Period:
Completed the study over the Clearly Defined.
Checked the working of FOSSology.
May 6 - May 14:
Refine the current architecture, if needed.
May 15 - May 27:
Get ready with all the resources, after studying in detail about them.
Code to build a prototype agent to check the working of REST API.
June 7 - June 26:
Integration of the prototype agent to fetch the desired output.
Test the prototype.

June 27 - July 10 :
Improving the Agent.
July 11 - July 21:
Code evaluation
Documentation
July 21 - August 1:
Final Submission.
August 2 - August 19:
Buffer Time.

It will be a good learning experience during the project and I will give my best to submit the project before the buffer time and complete all the modules as required but since this project needs to be tested repeatedly with different approaches and any bug or errors found needs to be solved under the given time period, I will work hard to keep the project against the clock.

Future Work:
Since the Clearly Defined also uses the FOSSology tool to summarize the license in it to produce the best result. Once the integration of the agent is done with the FOSSology, it will help the Clearly Defined to curate much more accurate data.

Availability during GSoC Project
My final semester will end in the second week of May. Hence, I’ll be able to dedicate myself to my GSoC project at Fossology continuously. I will have no other commitments during the GSoC period. I will be able to devote about 40 hours per week on my task and can extend my involvement if the need persists. I’m confident that I will complete my project in a timely manner.
Why me?
Dedicated to work for Open Source projects and make a contribution to society by completing this project.
Always curious and energetic to know about all the technology.
Love to implement my skills on the real-time application.
Passionate to learn.

Thank you, Google, Team FOSSology and The team involved in Summer of Code for organizing this wonderful internship session for the students to learn and contribute to Open Source.

Vivek Kumar
Undergraduate Fourth Year
Sathyabama Institute of science and technology, Chennai
