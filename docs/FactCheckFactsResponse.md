# FactCheckFactsResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**projectId** | **Int** |  | 
**enabled** | **Bool** | Fact Check is on for the project. When false data is empty. | 
**factSheet** | [**FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**filters** | [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] 
**maxFacts** | **Int** | The most facts that can be active at once | [optional] 
**factsStatus** | **String** | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off and for a fact sheet | [optional] 
**factsRefreshedAt** | **Date** |  | [optional] 
**total** | **Int** |  | 
**data** | [FactCheckFact] |  | 
**requestId** | **String** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


