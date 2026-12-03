# FactCheckFindingsResponseDataInner

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Int** |  | 
**title** | **String** | What the AI answers say | 
**truth** | **String** | What is true, from the brand&#39;s facts | [optional] 
**topic** | **String** |  | 
**severity** | **String** |  | 
**status** | **String** |  | 
**fixedAt** | **Date** | When someone marked the source of the error fixed | [optional] 
**answers** | **Int** | Answers in the window that repeat it | 
**share** | **Double** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**lastSeenAt** | **Date** | The latest answer in the window that repeats it | [optional] 
**ownSite** | **Bool** | A page of the brand&#39;s own site states it, so the fix is on that site | [optional] 
**factId** | **Int** | The fact it contradicts (GET /fact_check/facts) | [optional] 
**appUrl** | **String** | The finding&#39;s page in the app | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


