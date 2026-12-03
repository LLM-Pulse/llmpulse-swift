# FactCheckFact

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Int** |  | 
**statement** | **String** |  | 
**topic** | **String** |  | 
**status** | **String** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected | 
**period** | **String** | The period a fact sheet&#39;s figure covers, such as 9M 2026 or FY 2025; null for a fact that is simply true now and for every fact read from the website | [optional] 
**origin** | **String** | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team | 
**team** | **Bool** | Set by the brand&#39;s team rather than read from the site | 
**sourceUrl** | **String** |  | [optional] 
**observedOn** | **Date** | When the site was read for it | [optional] 
**originalStatement** | **String** | The site&#39;s wording, when the team reworded the fact | [optional] 
**conflictKey** | **String** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


