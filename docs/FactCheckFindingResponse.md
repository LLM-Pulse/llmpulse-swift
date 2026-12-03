# FactCheckFindingResponse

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
**projectId** | **Int** |  | 
**factSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**from** | **Date** |  | [optional] 
**to** | **Date** |  | [optional] 
**explanation** | **String** | Why the claim is wrong | [optional] 
**evidenceQuote** | **String** | What the brand&#39;s site says | [optional] 
**evidenceUrl** | **String** |  | [optional] 
**outdated** | **Bool** | The claim was true once; the site has since changed | [optional] 
**firstSeenAt** | **Date** |  | [optional] 
**lastSeenAt** | **Date** |  | [optional] 
**ownSite** | **Bool** | A page of the brand&#39;s own site states it | [optional] 
**fact** | [**FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional] 
**answers** | **Int** | Answers in the window that repeat it | 
**share** | **Double** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**models** | [FactCheckFindingResponseAllOfModels] | Answers that repeat it per AI model, all time | 
**examples** | [FactCheckFindingResponseAllOfExamples] | The latest answers that repeat it, all time (at most 5) | 
**pagesChecked** | **Bool** | False while the cited pages are still being read | [optional] 
**pages** | [FactCheckFindingResponseAllOfPages] | Cited pages that state the error | 
**granularity** | **String** | The tracking period of series: day, week or month; null for a not_error finding | [optional] 
**series** | [FactCheckSeriesPoint] | Share of the answers checked that repeat it, per tracking period | 
**fixImpact** | [**FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  | [optional] 
**appUrl** | **String** |  | [optional] 
**requestId** | **String** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


