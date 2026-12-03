# LocationsAPI

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createLocation**](LocationsAPI.md#createlocation) | **POST** /locations | Create a location
[**deleteLocation**](LocationsAPI.md#deletelocation) | **DELETE** /locations/{id} | Delete a location
[**findLocation**](LocationsAPI.md#findlocation) | **GET** /locations/lookup | Look up candidate locations
[**listLocations**](LocationsAPI.md#listlocations) | **GET** /dimensions/locations | List locations
[**updateLocation**](LocationsAPI.md#updatelocation) | **PATCH** /locations/{id} | Rename a location


# **createLocation**
```swift
    open class func createLocation(locationCreateRequest: LocationCreateRequest, completion: @escaping (_ data: LocationResponse?, _ error: Error?) -> Void)
```

Create a location

Saves a city as a tracking location in a project from either a city name query or explicit coordinates. kind is optional and only accepts city for now. When a query matches several ambiguous places, returns 422 ERR_LOCATION_AMBIGUOUS with the candidates list in error.meta.candidates. Coordinates, kind and country_code are fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let locationCreateRequest = LocationCreateRequest(projectId: 123, query: "query_example", label: "label_example", kind: "kind_example", latitude: 123, longitude: 123, countryCode: "countryCode_example", region: "region_example", city: "city_example", district: "district_example", postalCode: "postalCode_example", timezone: "timezone_example") // LocationCreateRequest | 

// Create a location
LocationsAPI.createLocation(locationCreateRequest: locationCreateRequest) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **locationCreateRequest** | [**LocationCreateRequest**](LocationCreateRequest.md) |  | 

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteLocation**
```swift
    open class func deleteLocation(projectId: Int, id: Int, deletePrompts: Bool? = nil, completion: @escaping (_ data: LocationDeleteResponse?, _ error: Error?) -> Void)
```

Delete a location

Discards a saved tracking location from a project. When tracked prompts still belong to the location, returns 409 ERR_LOCATION_IN_USE with error.meta.prompts_count unless delete_prompts=true is passed to delete those prompts first. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let projectId = 987 // Int | Project ID
let id = 987 // Int | Saved location ID
let deletePrompts = true // Bool | When true, also deletes tracked prompts attached to this location before discarding it (optional) (default to false)

// Delete a location
LocationsAPI.deleteLocation(projectId: projectId, id: id, deletePrompts: deletePrompts) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **Int** | Project ID | 
 **id** | **Int** | Saved location ID | 
 **deletePrompts** | **Bool** | When true, also deletes tracked prompts attached to this location before discarding it | [optional] [default to false]

### Return type

[**LocationDeleteResponse**](LocationDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **findLocation**
```swift
    open class func findLocation(projectId: Int, query: String, countryCode: String? = nil, completion: @escaping (_ data: LocationLookupResponse?, _ error: Error?) -> Void)
```

Look up candidate locations

Searches for candidate cities matching a query string and returns up to six normalized candidates in the canonical location format without saving them. Pass an optional country_code to narrow matches to one supported country. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let projectId = 987 // Int | Project ID
let query = "query_example" // String | City name to search for (at least 2 characters)
let countryCode = "countryCode_example" // String | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) (optional)

// Look up candidate locations
LocationsAPI.findLocation(projectId: projectId, query: query, countryCode: countryCode) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **Int** | Project ID | 
 **query** | **String** | City name to search for (at least 2 characters) | 
 **countryCode** | **String** | Optional ISO 3166-1 alpha-2 country code to narrow candidates to one supported country (e.g. US, ES) | [optional] 

### Return type

[**LocationLookupResponse**](LocationLookupResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listLocations**
```swift
    open class func listLocations(projectId: Int, countryCode: String? = nil, output: Output_listLocations? = nil, completion: @escaping (_ data: LocationsListResponse?, _ error: Error?) -> Void)
```

List locations

Lists the saved tracking locations for a project, optionally narrowed by country_code, together with each location's tracked prompt count. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let projectId = 987 // Int | Project ID
let countryCode = "countryCode_example" // String | One ISO country code or a comma-separated list (e.g. US,GB,DE) (optional)
let output = "output_example" // String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

// List locations
LocationsAPI.listLocations(projectId: projectId, countryCode: countryCode, output: output) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **Int** | Project ID | 
 **countryCode** | **String** | One ISO country code or a comma-separated list (e.g. US,GB,DE) | [optional] 
 **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**LocationsListResponse**](LocationsListResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateLocation**
```swift
    open class func updateLocation(id: Int, locationUpdateRequest: LocationUpdateRequest, completion: @escaping (_ data: LocationResponse?, _ error: Error?) -> Void)
```

Rename a location

Renames a saved tracking location. Only label can be changed; coordinates, kind and country_code remain fixed after creation. Requires a read_write API key. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let id = 987 // Int | Saved location ID
let locationUpdateRequest = LocationUpdateRequest(projectId: 123, label: "label_example") // LocationUpdateRequest | 

// Rename a location
LocationsAPI.updateLocation(id: id, locationUpdateRequest: locationUpdateRequest) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Int** | Saved location ID | 
 **locationUpdateRequest** | [**LocationUpdateRequest**](LocationUpdateRequest.md) |  | 

### Return type

[**LocationResponse**](LocationResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

