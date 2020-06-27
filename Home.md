Welcome to the online-banking-system wiki!

 Online Banking System
Software Requirements Specification


Final Version





Revision History
Date June 27,2020
Version Final
DescriptionSoftware Requirements Specification Document Final Release.
Author Baljeet Singh



Table of Contents
1.    Introduction    5

1.1    Purpose    5

1.2    Scope    5

1.3    Definitions, Acronyms and Abbreviations    6

1.4    References    6

1.5    Overview    6

2.    Overall Description    6

3.    Specific Requirements    8

3.1    Functionality    8

3.1.1    Logon Capabilities    8

3.1.2    Mobile Devices    8

3.1.3    Alerts    8

3.2    Usability    8

3.3    Reliability    8

3.3.1    Availability    9

3.3.2    Mean Time Between Failures (MTBF)    9

3.3.3    Mean Time to Repair (MTTR)    9

3.3.4    Accuracy    9

3.3.5    Maximum Bugs or Defect Rate    9

3.3.6    Access Reliability    9

3.4    Performance    9

3.4.1    Response Time    9

3.4.2    Administrator/Librarian Response    9
3.4.3    Throughput    9

3.4.4    Capacity    9

3.4.5    Resource Utilization    9

3.5    Supportability    9

3.5.1    Internet Protocols    9

3.5.2    Information Security Requirement    9
3.5.3    Billing System Data Compatibility    10
3.5.4    Maintenance    10

3.5.5    Standards    10

3.6    Design Constraints    10

3.6.1    Software Language Used   10

3.6.2    Development Tools    10

3.6.3    Class Libraries    10

3.7    On-line User Documentation and Help System Requirements    10

3.8    Purchased Components    10

3.9    Interfaces    11

3.9.1    User Interfaces    11

3.9.2    Hardware Interfaces    13

3.9.3    Software Interfaces    13

3.9.4    Communications Interfaces    13

3.10    Licensing Requirements    13

3.11    Legal, Copyright, and Other Notices    13

3.12    Applicable Standards    13

4.    Supporting Information    13



Software Requirements Specification 

Introduction
Online Banking System provides is specifically developed for online banking for Balance Enquiry,Funds Transfer to another account in the same bank, Request for cheque book/change of address/stop payment of cheques, Mini statements (Viewing Monthly and annual statements).The Traditional way of maintaining details of a user in a bank was to enter the details and record them. Every time the user need to perform some transactions he has to go to bank and perform the necessary actions, which may not be so feasible all the time. It may be a hard-hitting task for the users and the bankers too. The project gives real life understanding of Online Banking System and activities performed by various roles in the supply chain. Here, we provide an automation for banking system through Internet. Online Banking System project captures activities performed by different roles in real life banking which provides enhanced techniques for maintaining the required information upto- date, which results in efficiency. The project gives real life understanding of Online Banking System and activities performed by various roles in the supply chain.

Purpose
The purpose of Software Requirements Specification (SRS) document is to describe the external behavior of the Online Banking System. Requirements Specification defines and describes the operations, interfaces, performance, and quality assurance requirements of the Online Banking System. The document also describes the nonfunctional requirements such as the user interfaces. It also describes the design constraints that are to be considered when the system is to be designed, and other factors necessary to provide a complete and comprehensive description of the requirements for the software. The Software Requirements Specification (SRS) captures the complete software requirements for the system, or a portion of the system. Requirements described in this document are derived from the Vision Document prepared for the Online Bank System.

In present times, all major economic transactions have started taking place digitally. The major trends of modern digital transactions is substantiated by use of database management. These databases can be accessed by anyone with specific rights, and perform certain actions on it. The data update is done almost automatically and is much faster. 

Users can, in present days can access their accounts directly without going to a bank, making transfers, transactions and accessing cash directly without standing in long queues as was prevalent earlier using ATM machines.

On employee-side the data is much more organized, and accessing and performing actions on user accounts is easier for them. Due to this the bank has better work efficiency and customer experience improves as well.
Scope
The Software Requirements Specification captures all the requirements in a single document. The Online Banking System that is to be developed provides the members of the Bank user and bankers of the bank with account information, online fund transfer and many other facilities. The Online banking System is supposed to have the following features.

Non-paper transaction.

electronic check, draft and receipt instead of traditional documents, electronic cash, wallet and credit card instead of former bank-note, data telecom network instead of paper-file mail.

Convenience faster efficiency safe.

You can enjoy convenient, fast, efficient and safe service through our e- banking. You can use our online service unlimited of time and place to accomplish 3A service (anywhere, anyhow, anytime) 

The features that are described in this document are used in the future phases of the software development cycle. The features described here meet the needs of all the users. The success criteria for the system is based in the level up to which the features described in this document are implemented in the system.

Definitions, Acronyms and Abbreviations
BOB – Bank of baroda
Provided wherever necessary in the document.
PIN – Personal Identification Number

References
The SRS document uses the following documents as references: 

1.4.1 BOB Information Security Requirements: To provide security to the system based on the current security system currently used by UHCL.

1.4.2 The Billing System: To provide the interface between the system being developed and the billing system currently in use by UHCL to update the member account due as and when they Transfer the funds.

Overview
The SRS will provide a detailed description of the Online Banking System. This document will provide the outline of the requirements, overview of the characteristics and constraints of the system.
1.5.1 Section 2: This section of the SRS will provide the general factors that affect the product and its requirements. It provides the background for those requirements. The items such as product perspective, product function, user characteristics, constraints, assumptions and dependencies and requirements subsets are described in this section.

1.5.2 Section 3: This section of SRS contains all the software requirements mentioned in section 2 in detail sufficient enough to enable designers to design the system to satisfy the requirements and testers to test if the system satisfies those requirements.

Overall Description

Product Perspective

The Online Banking System is a package to be used by Bank customer to improve the efficiency of customer, Bank employees and Bank. The Online Banking  System to be developed benefits greatly the members and the customer of Bank of  baroda. The system provides  money transfer catalog and Account details to members and helps them on the Personal Account management. The real time system can keep the account record catalog  updated all the time so that the members get the updated information all the time.

The complete overview of the system is as shown in the overview diagram below: 
The product to be developed has interactions with the users: bank Members who are the customer and worker in the bank of baroda.

The product has to interact with other systems like: Internet, Billing System and the Bank database System.

                                                                                                                                                                                                                                                     
                                                     


Product Functions

The Online banking System provides online real time information about the funds available in the bank and the user information. The Product functions are more or less the same as described in the product perspective. The functions of the system include the system providing different type of services based on the type of users. 

The member should be provided with the updated information about the Accounts.
Provisions for the members to borrow the books they want, if all the other required rules hold good.
The member is given a provision to check his account information and change the account information any time in the given valid period.
The members are provided with the books available roster and allowed to choose the books, which they want to use in the coming up days.
The Banker can get the information about the members who have performed fund transfer.

User characteristics

The users of the system are bank members, banker and the administrators who maintain the system. The members and the banker are assumed to have basic knowledge of the computers and Internet browsing. The administrators of the system to have more knowledge of the internals of the system and is able to rectify the small problems that may arise due to disk crashes, power failures and other catastrophes to maintain the system. The proper user interface, users manual, online help and the guide to install and maintain the system must be sufficient to educate the users on how to use the system without any problems.

Constraints

The information of all the users must be stored in a database that is accessible by the Online banking System. 
The banking information system must be compatible with the Internet applications.
The Online banking System is connected to the server and is running all 24 hours a day. 
The users access the Online banking System from any computer that has Internet browsing capabilities and an Internet connection. 
The users must have their correct usernames and passwords to enter into the Online banking System.

Assumptions and dependencies

The users have sufficient knowledge of computers.
The computer should have Internet connection and Internet server capabilities.
The users know the English language, as the user interface will be provided in English


Specific Requirements 
This section describes in detail all the functional requirements.
Functionality
Logon Capabilities
The system shall provide the users with logon capabilities.
Mobile Devices
The Online Banking System is also supported on mobile devices such as cell phones.
Alerts
The system can alert the banker or the administrator in case of any problems.

Usability 
The system shall allow the users to access the system from the Internet using HTML or it’s derivative technologies. The system uses a web browser as an interface. 
Since all users are familiar with the general usage of browsers, no specific training is required.
The system is user friendly and self-explanatory.

Reliability 
The system has to be very reliable due to the importance of data and the damages incorrect or incomplete data can do.
Availability
The system is available 100% for the user and is used 24 hrs a day and 365 days a year. The system shall be operational 24 hours a day and 7 days a week.
Mean Time Between Failures (MTBF)
The system will be developed in such a way that it may fail once in a year.
Mean Time to Repair (MTTR)
Even if the system fails, the system will be recovered back up within an hour or less. 
Accuracy
The accuracy of the system is limited by the accuracy of the speed at which the employees of the bank and users of the bank use the system.
Maximum Bugs or Defect Rate
Not specified.
Access Reliability
The system shall provide 100% access reliability.

Performance
Response Time
The Splash Page or Information page should be able to be downloaded within a minute using a 56K modem. The information is refreshed every two minutes. The access time for a mobile device should be less than a minute. The system shall respond to the member in not less than two seconds from the time of the request submittal. The system shall be allowed to take more time when doing large processing jobs.
Administrator Response
The system shall take as less time as possible to provide service to the administrator or the banker.
Throughput
The number of transactions is directly dependent on the number of users, the users may be the Banker, employees of the Bank and also the people who use the Bank for loans, and checking online bank account.
Capacity
The system is capable of handling 1000 users at a time.
Resource Utilization
The resources are modified according the user requirements and also according to the books requested by the users.

Supportability
The system designers shall take in to considerations the following supportability and technical limitations.
Internet Protocols
The system shall be comply with the TCP/IP protocol standards and shall be designed accordingly.
Information Security Requirement
The system shall support the UHCL information security requirements and use the same standard as the UHCL information security requirements.
Billing System Data Compatibility
The member balance amount that will be calculated and sent to the billing system shall be compatible with the data types and design constraints of the billing system.
Maintenance
The maintenance of the system shall be done as per the maintenance contract.
Standards
The coding standards and naming conventions will be as per the American standards.
Design Constraints
Software Language Used
The languages that shall be used for coding the Online Bank System are Active Server Pages (ASP), Java Servlets, Java Server Pages (JSP), HTML, JavaScript, and VBScript. For working on the coding phase of the Online Bank System, the Internet Information Services (IIS) Server needs to be installed.
Development Tools
Will make use of the available Java Development Tool kits for working with Java Beans and Java Server Pages. Also will make use of the online references available for developing programs in ASP, HTML and the two scripting languages, JavaScript and VBScript.
Class Libraries
Will make use of the existing Java libraries available for JSP and Servlets. Also we need to develop some new libraries for the web-based application. Also will develop new programs using ASP and scripting languages.

On-line User Documentation and Help System Requirements
Online help is provided for each of the feature available with the Online Bank System. All the applications provide an on-line help system to assist the user. The nature of these systems is unique to application development as they combine aspects of programming (hyperlinks, etc) with aspects of technical writing (organization, presentation). Online help is provided for each and every feature provided by the system.

The User Manual describes the use of the system to Banker and Employees. It describes the use of the system on mobile systems. The user manual should be available as a hard copy and also as online help. 

An installation document will be provided that includes the installation instructions and configuration guidelines, which is important to a full solution offering. Also, a Read Me file is typically included as a standard component. The Read Me includes a “What’s New With This Release” section, and a discussion of compatibility issues with earlier releases. Most users also appreciate documentation defining any known bugs and workarounds in the Read Me file. 

Since the installation of Online Bank System is a complex process, our experts will do it. So an installation Guide will not be provided to the user.

Purchased Components
The System Administrator will need to purchase the license for IIS Server. Mostly it is available with Windows Environment. So the system need not purchase any licensing products.
Interfaces
User Interfaces
Will make use of the existing Web Browsers such as Microsoft Internet Explorer or Netscape. The user-interface of the system shall be designed as shown in the user-interface prototypes.
Hardware Interfaces
The existing Local Area Network (LAN) will be used for collecting data from the users and also for updating the Bank Catalogue.
Software Interfaces
A firewall will be used with the server to prevent unauthorized access to the system.
Communications Interfaces
The Online Bank System will be connected to the World Wide Web.

Licensing Requirements
The usage is restricted to only BOB Bank who is performing the Online Bank transection.
Legal, Copyright, and Other Notices
Online Bank System is a trademark of BOB and cannot be used without its consent.
Applicable Standards
The ISO/IEC 6592 guidelines for the documentation of computer based application systems will be followed.
Supporting Information
The use-case storyboards or the user-interface prototypes are not available. The appendices are not to be considered as part of the requirements.

