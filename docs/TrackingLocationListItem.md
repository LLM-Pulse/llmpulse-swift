# TrackingLocationListItem

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Int** |  | 
**label** | **String** | Display label unique within the project | 
**kind** | **String** | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) | 
**latitude** | **Double** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places | 
**longitude** | **Double** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places | 
**radiusM** | **Int** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) | 
**countryCode** | **String** | ISO 3166-1 alpha-2 country code | 
**region** | **String** | State, province or region name | 
**city** | **String** | City name | 
**district** | **String** | District or neighborhood name | 
**postalCode** | **String** | Postal code | 
**timezone** | **String** | IANA timezone identifier (e.g. Europe/Madrid) | 
**promptsCount** | **Int** | Active prompts attached to this location | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


