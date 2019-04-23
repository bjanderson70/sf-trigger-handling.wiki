![logo](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/logo.png)
# Welcome to the sf-trigger-handling 
> _(part of the **_cross-cutting-concern_** add-ons wiki!)_

### Version 0.9.0.0

## What is it?
This add-on is a part of cross-cutting concerns/aspects consist of security,caching, exception handling, logging, etc. These aspects transcend into other concerns (i.e., layers). In a simple layered architecture you have three common layers: Presentation, Business and Data. This add-on is a part of the common layer within Salesforce. This layer is provided in order to help isolate the handlers within your organization for ease of maintenance, isolation of testing and control of injection.

## What is the value?
Trigger handling is controlled by many frameworks. This add-on does not prescribe to the other frameworks. Instead, it provides the user the ability to inject trigger handlers into your Org without dictating the larger aspect of trigger handling (i.e. recursion, initial invocation from a Domain class, etc.). 

The value lies in being consistent, reliable, reusable and flexible; understanding one size does not fit all.

## Why do it?
The ability to control injection into the environment is an important aspect in order to be flexible to the business needs. Often business requirements change and code must be agile in order to adapt quickly to this dynamic, ever-changing, environment. Agility depends more commonly on the design as oppose as to the driving methodology. Brittle and fragile code will never make an **AGILE PROCESS** more agile. I kindly refer to **Uncle Bob** and what makes a [good design](https://fi.ort.edu.uy/innovaportal/file/2032/1/design_principles.pdf)

# Overview 
The diagram below shows the Trigger Handling within the Salesforce environment. The basic premise is to incorporate various handlers based on the domains (i.e. Account, Contact, Lead, etc.) . The handlers will look for the domain trigger handlers via the configuration information ( contained in the custom metadata) based on their respective environments (Test, Debug, Production). As longs as developers follow the design below new trigger handling domains can easily be injected in the environment.
![overall-design](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_classes.png)

For example, the two classes, **accc_TestTriggerHandlerForContactTest** and **accc_TestTriggerHandlerForAccountTest** below inherit from **accc_TriggerHandlerBase**, All developers writing trigger handlers must inherit from **accc_TriggerHandlerBase**.

![Base Inheritance](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/thb_inheritance.png)

The overall design is shown below.

![Core Design](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_core.png)

# Design Patterns
**Chain of Responsibility** is used to manage the trigger handlers that are contrlled by the base Domain (ie. _YourDomainBase_). This provides a sequential processing of the trigger handlers from the base class. There is no need to modify the child domain classes (i.e. _xxx_AccountDomain, xxx_ContactDomain_, etc.) unless the child DOES NOT want to participate in the configured trigger handling. These handlers are injected via custom metadata; configured at run time and processed in the order listed. The **Builder**, _accc_TriggerHandlerChainBuilder_, is used by the **Mediator**, _accc_TriggerChainManager_, to build the components associated with the Trigger handling mechanism. The **Builder** will pull information from the custom metadata model, **accc_Trigger_Handler_MetaData_Model__mdt**. In addition, the trigger handlers may throw an exception which will be caught within _xxx_ContactDomain_. There is flag that will either allow the trigger handler process to continue or to abort the rest of the handlers

# Responsibilities of Developers
The developers/architects will be responsible for writing the concrete class, I.e._ <Prefix>_TriggerHandlerAccountChain_, _<Prefix>_TriggerHandlerContactChain_, etc. which should inherit (extends)  from **accc_TriggerHandlerBase**.  As a suggestion, the concrete classes could have a three letter prefix, which provides enough uniqueness for new handlers. For example, new trigger handlers for the contact domain,  could be , **mdm1_TriggerHandlerContactChain** and **mdm2_TriggerHandlerContactChain**. All the developer would need to do is write their logic for their class by overriding only the appropriate trigger event method.. The numbers in the prefix indicate the ordering; thus, _mdm1_ would be executed before _mdm2_ .

The above classes would ALL inherit from _accc_TriggerHandlerBase_. The example below shows how two test classes were used to validate the trigger handler behavior.  For example, in the diagram below the two classes inherit from _accc_TriggerHandlerBase_. The class _accc_TestTriggerHandlerForAccountTest_, overrides the **on Before Insert** trigger method.

![Inheritance](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/thb_inheritance.png)

# Custom Metadata Updates
The custom metadata type, **accc_Trigger_Handler_MetaData_Model__mdt** , shows the information required to inject new trigger handlers into an Salesforce Organization's core.

![core cmdt](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_custom_metadata_core.png)

There are already two entries, for Account and Contact, which are used for testing; as noted by the Environment. These two entries must be left in for testing and as new trigger handlers are introduced you should follow the same format. It should be noted that the framework checks for duplicate handlers.

![sample cmdt](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_sampl_cmdt_with_test.png)

# Creating a new entry
Below represents the information required to have a trigger handler injected into the core. 
* **Label and Name** are unique names across the custom metadata model for the trigger handlers.
* **Environment** represents where to use the trigger handler (Test, Production, Debug).
* **Domain** represents the Sobject Name (Standard or Custom); i.e. Account, Contact, etc.
* **Trigger Classes** represents a comma delimited ordered collection of handlers to be invoked based on the trigger event. User needs to ensure they inherit from _accc_TriggerHandlerBase_ and override the appropriate methods (trigger events).
* **Active** indicates if the trigger handlers are invokable
* **Continue If Exception** continue to the next handler in the event of an exception.
* **Performance Metrics**  gathers performance metrics on each handler

![How to](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_sampl_cmdt_with_howto.png)

# Testing Trigger Handlers – Developers
The custom metadata provides developers the ability to test and debug their handlers without injecting into the _**production**_ environment. In production, ONLY trigger handlers marked in the environment as production and marked as _**active**_ will be injected into the core for execution.
