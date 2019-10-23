![logo](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/logo.png)
# Welcome to the sf-trigger-handling 
> _(part of the **_cross-cutting-concern_** add-ons wiki!)_

### Version 1.0.0.0

## What is it?
This add-on is a part of the common layer within Salesforce. This layer is provided in order to help isolate the handlers within your organization for ease of maintenance, isolation of testing and control of injection. A collateral benefit of this frameworks is that you **do not need a trigger** in order to invoke. Once you have tested the handler then you can wire the actual trigger to start the process!

![HighLevel View](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_highlevel.png)

![HighLevel Flow](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_flow.png)

Allowing developers the ability run and test in isolation without conflict from other teams/developers in the **SAME** Org. **Note**, handlers _can be wired to pass information from one handler to the next_. It would be very simple to do but considered a _future update_.

## What is the value?
Trigger handling is controlled by many frameworks. This add-on does not prescribe to the other frameworks. Instead, it provides the user the ability to inject trigger handlers into your Org without dictating the larger aspect of trigger handling (i.e. recursion, initial invocation from a Domain class, etc.). 

The value lies in being consistent, reliable, reusable and flexible; understanding one size does not fit all.

## Why do it?
The ability to control injection into the environment is an important aspect in order to be flexible to the business needs. Often business requirements change and code must be agile in order to adapt quickly to this dynamic, ever-changing, environment. Agility depends more commonly on the design as oppose as to the driving methodology. Brittle and fragile code will never make an **AGILE PROCESS** more agile. I kindly refer to **Uncle Bob** and what makes a [good design](https://fi.ort.edu.uy/innovaportal/file/2032/1/design_principles.pdf)

# Overview 
The diagram below shows the Trigger Handling within the Salesforce environment. The basic premise is to incorporate various handlers based on the domains (i.e. Account, Contact, Lead, etc.) . The handlers will look for the domain trigger handlers via the configuration information ( contained in the custom metadata) based on their respective environments (Test, Debug, Production). As longs as developers follow the design below new trigger handling domains can easily be injected in the environment.
![overall-design](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_classes.png)

For example, the two classes, **accc_TestTriggerHandlerForContactTest** and **accc_TestTriggerHandlerForAccountTest** below inherit from **accc_TriggerHandlerBase**; all developers writing trigger handlers must inherit from **accc_TriggerHandlerBase**.

![Base Inheritance](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/thb_inheritance.png)

The overall design is shown below.

![Core Design](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_core.png)

# Design Patterns
**Chain of Responsibility** is used to manage the trigger handlers that are controlled by the base Domain (ie. _YourDomainBase_ (assuming, **not required**, you use [FFLIB Common Library](https://github.com/financialforcedev/fflib-apex-common) ). This provides a sequential processing of the trigger handlers from the base class. There is no need to modify the child domain classes (i.e. _xxx_AccountDomain, xxx_ContactDomain_, etc.) unless the child DOES NOT want to participate in the configured trigger handling. These handlers are injected via custom metadata; configured at run time and processed in the order listed. The **Builder**, _accc_TriggerHandlerChainBuilder_, is used by the **Mediator**, _accc_TriggerChainManager_, to build the components associated with the Trigger handling mechanism. The **Builder** will pull information from the custom metadata model, **accc_Trigger_Handler_MetaData_Model__mdt**. In addition, the trigger handlers may throw an exception which will be caught within _BaseDomain_. There is flag that will either allow the trigger handler process to continue or to abort the rest of the handlers

# Responsibilities of Developers
The developers/architects will be responsible for writing the concrete class, I.e. <Prefix>_TriggerHandlerAccountHandler_, <Prefix>_TriggerHandlerContactHandler_, etc. which should inherit (extends)  from **accc_TriggerHandlerBase**.  As a suggestion, the concrete classes could have a three letter prefix, which provides enough uniqueness for new handlers. For example, new trigger handlers for the contact domain,  could be , **mdm1_TriggerHandlerContactHandler** and **mdm2_TriggerHandlerContactHandler**. All the developer would need to do is write their logic for their class by **overriding only** the appropriate trigger event method. The numbers in the prefix is only a suggestion; _mdm1_ would be executed before _mdm2_ **imply no Ordering**; that is controlled in how you order the entries in the custom metadata type.

The above classes would ALL inherit from _accc_TriggerHandlerBase_. The example below shows how two test classes were used to validate the trigger handler behavior.  For example, in the diagram below the two classes inherit from _accc_TriggerHandlerBase_. The class _accc_TestTriggerHandlerForAccountTest_, overrides the **on Before Insert** trigger method.

![Inheritance](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/thb_inheritance.png)

# Custom Metadata Updates
The custom metadata type, **accc_Trigger_Handler_MetaData_Model__mdt** , shows the information required to inject new trigger handlers into an Salesforce Organization's core.

![core cmdt](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_custom_metadata_core.png)

There are already two entries, for Account and Contact, which are used for testing; as noted by the Environment. These two entries must be left in for testing; as new trigger handlers are introduced you should follow the same format. It should be noted that the framework checks for duplicate handlers.

![sample cmdt](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_sampl_cmdt_with_test.png)

# Creating a new entry
Below represents the information required to have a trigger handler injected into the core. 
* **Label and Name** are unique names across the custom metadata model for the trigger handlers.
* **Environment** represents where to use the trigger handler (Test, Production, Debug).
* **Domain** represents the Sobject Name (Standard or Custom); i.e. Account, Contact, etc.
* **Trigger Classes** represents a comma delimited ordered collection of handlers to be invoked based on the trigger event. User needs to ensure they inherit from _accc_TriggerHandlerBase_ and override the appropriate methods (trigger events).
* **Active** indicates if the trigger handlers are invocable
* **Continue If Exception** continue to the next handler in the event of an exception.
* **Performance Metrics**  gathers performance metrics on each handler

![How to](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_sampl_cmdt_with_howto.png)

# Testing Trigger Handlers – Developers
The custom metadata provides developers the ability to test and debug their handlers without injecting into the _**production**_ environment. In production, ONLY trigger handlers marked in the environment as **production** and marked as _**active**_ will be injected into the core for execution.

## Testing DOES NOT rely on a Trigger being created
Developers do not have to have a trigger defined in order to test the functionality! This provides the ability to test and develop in isolation and then stitch together the composition within the framework. The code example below, provides the ability to Test the handler without a trigger.

```Java
@isTest
private class accc_TestTriggerHandlerForAccountTest  {
	public static final String OBIC_TEST = accc_TestTriggerHandlerForAccount.OBIC;

	// IF TESTS FAIL HERE ... did you add 'accc_TestTriggerHandlerForAccount'
	// into the custom metadata under 'Test' and made Active
	//
	// This is ALL we overwriten in accc_TestTriggerHandlerForAccountTest, and so we test
	// that method we wrote as follows:
	@isTest
	static void testonBeforeInsertChild() {
		// arrange/assign/act
		accc_TestTriggerHandlerForAccountTest.cannotAssumeWeAreWireIntoTriggerHandler('Account');
		// assert -- in our simple case, we write a local buffer cache and check that it flowed in/out
		system.assertEquals(true, accc_ApexUtilities.containsInTestLog(OBIC_TEST));
	}

	/**
	 * @description used to fire the trigger handler. Normally,
	 * this is fire when the handler function is wired into your trigger framework.
         * However, cannot assume a TRIGGER is defined, so test without
	 * 
	 * @param domain name (Account, Contact, etc.) used in the lookup in the metadata
	 */
	static void cannotAssumeWeAreWireIntoTriggerHandler(String domain) {
                // the mediator will invoke the builder to build the chain of handlers using both 
                // the domain name and environment ( in this case, because, it is within a TEST, the env is Test)
		accc_TriggerHandlerChainManager mgr = new accc_TriggerHandlerChainManager(accc_ApexEnvironment.getEnvironment());
                // get out chain of handlers
		accc_IHandlerChain chain = mgr.createHandlerChainByDomain(domain);
                // Minimal behavior is tested as we are not expecting an exception; nor handling here
                // iterate over the list; here we are ONLY testing our OnBeforeInsert
		while (chain != null ) {
			// invoke the event we want ( we are not passing in any data/records)
			chain.getHandler().onBeforeInsertChild(null);
			// get next handler in the chain
			chain = chain.getNext();
		}
	}
	

} // end of accc_TestTriggerHandlerForAccountTest
```
The above example just requires the associated trigger handler to be wired into the Test environment of the custom metadata. **No trigger is required to test**. The example above simply has the trigger handler writes information into a log buffer to validate actions and behavior. Note, if your functionality actually performed some CRUD, once could validate that as well.

# Sample - Putting it All Together
Assuming you do you have a Trigger Framework, i.e., [FFLIB](https://github.com/financialforcedev/fflib-apex-common). You can use the _accc_TriggerMediator_ to glue the Trigger Framework to the Handlers. The information below is encapsulated in the  _accc_TriggerMediator_ class.

```Apex
	    static accc_TriggerMediator triggerMediator = new accc_TriggerMediator(Account.class);
        //
        // :
        //
		// invoke trigger handlers related to the BeforeDelete ( this is just one example)
		Boolean result = triggerMediator.execute(accc_TriggerHelperClass.TriggerState.BeforeDelete);
        // returns true if successful; false if an exception occurs and not handled
        //
```
***
As you read further in the following dialog, you may recognize the functionality implemented in **FFLIB**. Most of the information below is encapsulated in the  _accc_TriggerMediator_ class.

Within a base domain class, you would have overridden all the different trigger events {before,after}. It is assumed that you created a Base Domain in order to have factored out the common behavior from the children. In your base domain you expose the trigger events to the children to override (_if needed_). However, the base domain class, using the trigger handler, takes care of invoking the chain of handlers (_without burdening the children_), as shown below,
_Note, this example just shows handling the **BeforeUpdate** event within a base class._

![Core Design](https://github.com/bjanderson70/sf-trigger-handling/blob/master/imgs/th_BaseDomainExample.png)

```Apex
public virtual void onBeforeUpdateChild(Map<Id, SObject> existingRecords) {
		 
                // get the chain based on environment and domain (i.e. Account, Contact, etc.)
		accc_IHandlerChain chain = this.theTriggerChain();

		// invoke trigger handlers for Before Update
		this.triggerHandlerInvocation(chain,
		                              accc_TriggerHelperClass.TriggerState.BeforeUpdate,
		                              existingRecords,
		                              this.theTriggerManager().continueIfException,
		                              this.theTriggerManager().performanceMetrics
		                             );
	}// end of onBeforeUpdateChild
```
***

The **theTriggerChain** method looks like:

```Apex

/**
	* @brief Trigger Handler Chain based on the Domain
	* @description Trigger Handler Chain based on the Domain
	* @return return the chain based on the domain; we already have a manager in the right environment
	*/
	@TestVisible
	protected accc_IHandlerChain theTriggerChain() {
                // customSettingName == Domain ... Account, Contact, etc.
		// check cached value -- customSettingName --> returns the domain ( Account, Contact, etc.)
                // (note, base.m_triggerChain is the Map, ie. Map<String,accc_IHandlerChain>, using the domain name
                // to index into the chain (caching to avoid overhead)
		accc_IHandlerChain chain = this.m_triggerChain.get(this.customSettingName);
		// if not in cache, get it, then add into cache
		if ( chain == null ) {
			chain = this.theTriggerManager().createHandlerChainByDomain(this.customSettingName);
			// cache mechanism not shown
                               :
		}
		return chain;
	} // end of theTriggerChain

```

***

And **triggerHandlerInvocation** method could look like:
```Apex
	/**
	 * @description Call the trigger handlers based on which event state ( before/after)
	 * **** COULD BE REFACTORED
	 *
	 * @param chain the trigger handler chain chain
	 * @param state which trigger event
	 * @param existingRecords existing records, if any
	 * @param continueIfException continue if trigger handler exception
	 * @param performanceMetrics getting performance metrics for each handler
	 * @param exceptionMessage exception message if trigger handler chain not created
	 */
	@TestVisible
	protected virtual Boolean triggerHandlerInvocation(accc_IHandlerChain chain,
	        accc_TriggerHelperClass.TriggerState state,
	        Map<Id, SObject> existingRecords,
	        Boolean continueIfException ,
	        Boolean performanceMetrics,
	        String exceptionMessage) {
		Boolean successful = false;
		string excpMsg = string.isBlank(exceptionMessage) ? EXCEPTION_ON_BAD_HANDLER_CHAIN : exceptionMessage;
		Exception hasException = null;

		// is there work to perform ( chain)
		if ( chain != null ) {
			accc_ITriggerHandler handler = null;

			// iterate over the chain of trigger handlers
			while ( chain != null ) {
				// get our current handler
				handler = (accc_ITriggerHandler) chain.getHandler();
				// if the trigger handler was valid (of type accc_ITriggerHandler ) continue
				if ( handler != null ) {
					// we have a handler, then true
					successful = true;
					// call the handler in the chain, return the exception, if any
					hasException = this.callHandler(handler, state, existingRecords, performanceMetrics);
                                          // set our state
					successful= hasException == null;
                                        // do we continue after and exception
					if ( !successful && !continueIfException ) {
                                           return successful;
					}
	
				} else {
					// we have no handler
					successful = false;
					// our handler was bad ( probably inherited from the wrong type or
					// incorrectly entered by name )
					accc_ApexUtilities.log(excpMsg + chain);
				}// end if handler
				// get the next trigger handler in the chain
				chain = chain.getNext();

			} // end while
		} // end of chain
		return successful;
	}// end of triggerHandlerInvocation

```

***

And finally, **callHandler**, looks like:
```Apex
	/**
	 * @description we have a trigger handler; invoke the operation
	 *
	 * @param state which trigger event
	 * @param existingRecords existing records, if any
	 * @param continueIfException continue if trigger handler exception
	 * @param performanceMetrics getting performance metrics for each handler
	 * @return Exception, if any from the handler
	 */
	protected virtual Exception callHandler( accc_ITriggerHandler handler,
	        accc_TriggerHelperClass.TriggerState state,
	        Map<Id, SObject> existingRecords,
	        Boolean performanceMetrics) {

		accc_ApexPerformanceMetrics metrics = performanceMetrics ? new accc_ApexPerformanceMetrics('Start') : null;
		Exception handlerException = null;

		// log start of our handler's performance
		if ( performanceMetrics) {
			accc_ApexUtilities.log(metrics.toString());
		}
		//
		// Here we check which trigger event to perform; if we get an exception
		// we check the continue-if-exception flag to determine whether to log and
		// continue, or log and break
		//
		try {

			if ( state == accc_TriggerHelperClass.TriggerState.BeforeInsert ) {
				handler.onBeforeInsertChild(this.Records);
			} else if ( state == accc_TriggerHelperClass.TriggerState.BeforeUpdate ) {
				handler.onBeforeUpdateChild(this.Records, existingRecords);
			} else if ( state == accc_TriggerHelperClass.TriggerState.BeforeDelete ) {
				handler.onBeforeDeleteChild(this.Records);
			} else if ( state == accc_TriggerHelperClass.TriggerState.AfterInsert ) {
				handler.onAfterInsertChild(this.Records);
			} else if ( state == accc_TriggerHelperClass.TriggerState.AfterUpdate ) {
				handler.onAfterUpdateChild(this.Records, existingRecords);
			} else if ( state == accc_TriggerHelperClass.TriggerState.AfterDelete ) {
				handler.onAfterDeleteChild(this.Records);
			} else if ( state == accc_TriggerHelperClass.TriggerState.AfterUndelete ) {
				handler.onAfterUndeleteChild(this.Records);
			}

			// ***************** [START] use for testing ***************
                        // we may want to force an exception into the stream for testing
			if (System.Test.isRunningTest() ) {
                                // was the exception trigger from user during testing
				if ( my_DomainBase.m_causeException == true ) {
					throw new accc_ApexApplicationException(USED_FOR_EXCEPTION_MSG);
				}
			}
			// ***************** [END] use for testing ****************
		} catch (Exception excp) {
			handlerException = excp;
			//', Exception Msg:' + excpMsg +
			accc_ApexUtilities.log(excp.getMessage() +  ', Trigger Handler:' + handler + ', Trigger State:' + state );
		}
		// log the end of the handlers' performance
		if ( performanceMetrics) {
			metrics.message ='End';
			accc_ApexUtilities.log(metrics.toString());
		}
		return handlerException;
	} // end of callHandler
```
