# FactCheckSheet

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Int** | Pass it as fact_sheet_id to the other Fact Check endpoints | 
**name** | **String** |  | 
**period** | **String** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional] 
**status** | **String** | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results | 
**checksFrom** | **Date** | It checks answers from this day | 
**checksUntil** | **Date** | The last day it checks answers, or null to check until another fact sheet replaces it | [optional] 
**collection** | [**FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional] 
**facts** | **Int** | Accepted facts it checks answers against | 
**answersChecked** | **Int** | Answers it checked to date | 
**errors** | **Int** | Its confirmed errors | 
**createdAt** | **Date** |  | [optional] 
**appUrl** | **String** | The fact sheet&#39;s results in the app | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


