---
layout: default
title: Developer API
nav_order: 99
parent: User Guide
has_children: false
---

# Using DLRS through the Developer API

Declarative Lookup Rollup Summaries includes globally exposed methods for driving it directly through Apex or other tools. This enables you to do things like have your own triggers or only invoke DLRS under limited or explicit conditions. You can use the Bypass API to control which rollups are evaluated, disabling specific or all rollups for that transaction.

## dlrs.RollupService

### dlrs.RollupService.triggerHandler

DLRS generated triggers or customer-managed triggers can invoke this as a clean handoff when a trigger runs, it will collect the Trigger variables and process rollups for `Realtime` and `Watch for Changes and Process Later` modes.

```apex
/**
  * Apex Trigger helper, automatically resolves child records to process via LREngine and lookups described in RollupSummary
  *    also determines if based on the old trigger records if the rollup processing needs to occur
  * @param childObjectType This can be used in cases where the prior overload was used and the Id.getSObjectType method fails to return the SObjectType (see Issue 17 in the repo)
  **/
global static void triggerHandler(SObjectType childObjectType);
```

### dlrs.RollupService.rollup

Pass a prepared list of `dlrs.RollupService.RollupToCalculate`, DLRS will calculate the values and apply DML on your behalf.

```apex
/**
  * Executes Process Builder rollups
  **/
global static void rollup(List<dlrs.RollupService.RollupToCalculate> rollupsToCalculate);
```

Same overall processing and code path as `Realtime` and `Watch for Changes and Process Later` modes but instead runs only rollups in `Developer` mode. Existing and New records are for determining which records changed, rollup values are still taken from SOQL queries.

```apex
/**
  * Developer API for the tool, only executes Rollup Summaries with Calculation Mode set to Developer
  *
  * Automatically resolves child records to process via LREngine and lookups described in RollupSummary
  *    also determines if based on the old records if the rollup processing needs to occur
  *
  * @param existingRecords Deleted or existing version of Updated records
  * @param newRecords Inserted/Updated/Undeleted records
  * @param sObjectType SObjectType of the existing/new records
  *
  * @usage rollup(Trigger.oldMap, Trigger.newMap, Account.SObjectType)
  *
  * @remark All SObjects (existing and new) must be of the same SObjectType
  * @remark Supports mixture of old/new records.  For example, you can include a record in existing
  *         that was deleted and a record in new that was inserted.
  **/
global static void rollup(
  Map<Id, SObject> existingRecords,
  Map<Id, SObject> newRecords,
  Schema.SObjectType sObjectType);
```

Invokes DLRS for a set of child records that you want to evaluate rollups for, using those records to determine which rollups to run and which parents to target. Rollup values are taken from SOQL queries. DML is _not_ performed, parent records are returned from the method and you evaluate the results and perform DML independently.

```apex
/**
  * Developer API for the tool, only executes Rollup Summaries with Calculation Mode set to Developer
  *
  * @param childRecords Child records being modified
  * @returns Array of master records containing the updated rollups, calling code must perform update DML operation
  **/
global static List<SObject> rollup(List<SObject> childRecords);
```

### dlrs.RollupService.runJobToCalculate

Initiate a _Full Recalculate_ for a given rollup by passing in the rollup's unique name with an optional string _where clause_ to filter to specific parent records.

```apex
/**
  * Starts the Job to recalculate the given rollup
  **/
global static Id runJobToCalculate(String lookupId);
```

```apex
/**
  * Starts the Job to recalculate the given rollup filtering the master object records by the WHERE clause
  **/
global static Id runJobToCalculate(
  String lookupId,
  String masterWhereClause
);
```

### dlrs.RollupService.runJobToProcessScheduledItems

Start the `dlrs.RollupJob` batch job to process any `dlrs__LookupRollupSummaryScheduleItems__c` records in your org.

```apex
/**
  * Starts the Job to process the scheduled items for rollup
  **/
global static Id runJobToProcessScheduledItems();
```

### dlrs.RollupService.RollupToCalculate

`dlrs.RollupService.RollupToCalculate` is a paired parent record id and rollup unique name that you want DLRS to recalculate for you. Pass a list of those to `dlrs.RollupService.rollup` for DLRS to calculate and apply those changes to the parent record on your behalf.

```apex
/**
  * Describes a specific rollup to process
  **/
global class dlrs.RollupService.RollupToCalculate {
  global Id parentId;
  global String rollupSummaryUniqueName;
}
```

### dlrs.RollupService.testHandler

Useful if you have custom code that needs to invoke DLRS to get code coverage.

```apex
/**
  * Apex Test handler (call from Apex Test only)
  **/
global static void testHandler(SObject dummyChildRecord);
```

## Rollup Bypass API

DLRS supports disabling a rollup just for the current transaction. Using these APIs affects only the current transaction and changes do not persist. Use these when you know that a rollup is not needed and you want to save CPU time, or when you know DLRS taking action won't work or will cause undesired outcomes.

### dlrs.RollupService.isBypassed

```apex
/**
  * Allows the subscriber to check if a specific rollup is bypassed or not.
  */
global static Boolean isBypassed(String rollupName);
```

### dlrs.RollupService.bypass

```apex
/**
  * Allows the bypass of a rollup, given its unique name.
  */
global static Boolean bypass(String rollupName);
```

### dlrs.RollupService.bypassAll

```apex
/**
  * Allow the bypass of all rollups for this transaction, can be cleared with "clearAllBypasses" method
  */
global static void bypassAll();
```

### dlrs.RollupService.clearBypass

```apex
/**
  * Clears the bypass of a rollup, given its unique name.
  */
global static Boolean clearBypass(String rollupName);
```

### dlrs.RollupService.clearAllBypasses

```apex
/**
  * Clears the bypass of all rollups.
  */
global static void clearAllBypasses();
```

## dlrs.RollupJob

The `dlrs.RollupJob` class' responsibility is to process `dlrs__LookupRollupSummaryScheduleItems__c` records that are added by a rollup in `Watch for Changes and Process Later` mode, or when a parent is merged. (Schedule Items are used to allow time for the merge to settle before we recalculate, even if the rollup is in `Realtime` mode.)

It is set to global access so it can be scheduled directly from Apex or the Setup > Apex Classes screen's _Schedule Apex_ button. We recommend using the `Manage Rollup Job` button on the main app page for the best scheduling experience.

```apex
/**
 * Processes chunks of Rollup Summary Schedule records on a scheduled basis
 **/
global with sharing class dlrs.RollupJob implements Schedulable, Database.Batchable<sObject> {}
```

## dlrs.RollupActionCalculate

`dlrs.RollupActionCalculate` is an Invocable Action making it available for Flow or other tools.

The `calculate` invocable method takes a list of `dlrs.RollupActionCalculate.RollupToCalculate` as the work list to process. Each instance holds the parent record's id and the unique name of the rollup that should be run. Include one object instance for each parent & rollup pair that needs to be evaluated.

### dlrs.RollupActionCalculate.RollupToCalculate

```apex
/**
  * Describes a specific rollup to process
  **/
global class dlrs.RollupActionCalculate.RollupToCalculate {
  @InvocableVariable(label='Parent Record Id' required=true)
  global Id ParentId;
  @InvocableVariable(label='Rollup Summary Unique Name' required=true)
  global String RollupSummaryUniqueName;
}
```

### dlrs.RollupActionCalculate.calculate

```apex
  @InvocableMethod(
    label='Calculates a rollup'
    description='Provide the Id of the parent record and the unique name of the rollup to calculate, you specify the same Id multiple times to invoke multiple rollups'
  )
  global static void calculate(List<dlrs.RollupActionCalculate.RollupToCalculate> rollupsToCalculate)
```
