# ProjectsAPI

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createProject**](ProjectsAPI.md#createproject) | **POST** /projects | Create a project (fast mode)
[**createProjectDraft**](ProjectsAPI.md#createprojectdraft) | **POST** /project_drafts | Start a project draft (wizard step 1)
[**deleteProject**](ProjectsAPI.md#deleteproject) | **DELETE** /projects/{id} | Delete a project
[**finalizeProjectDraft**](ProjectsAPI.md#finalizeprojectdraft) | **POST** /project_drafts/{id}/finalize | Finalize a draft into a real project
[**getProjectDetails**](ProjectsAPI.md#getprojectdetails) | **GET** /dimensions/projects/{id} | Project details
[**getProjectDraft**](ProjectsAPI.md#getprojectdraft) | **GET** /project_drafts/{id} | Read a project draft
[**listLocales**](ProjectsAPI.md#listlocales) | **GET** /dimensions/locales | List locales with data
[**listModels**](ProjectsAPI.md#listmodels) | **GET** /dimensions/models | List models with data
[**listProjects**](ProjectsAPI.md#listprojects) | **GET** /dimensions/projects | List projects
[**updateProject**](ProjectsAPI.md#updateproject) | **PATCH** /projects/{id} | Update a project profile (Brand Book)
[**updateProjectDraft**](ProjectsAPI.md#updateprojectdraft) | **PATCH** /project_drafts/{id} | Submit a wizard step


# **createProject**
```swift
    open class func createProject(projectCreateRequest: ProjectCreateRequest, completion: @escaping (_ data: ProjectCreateResponse?, _ error: Error?) -> Void)
```

Create a project (fast mode)

Create a complete project in one call: project fields, prompts (queued for execution and categorization), collections tagging those prompts, competitors, weekly email subscription. With pitch true it creates a pitch project instead: a one-off snapshot for a prospect that runs once, takes no project slot and is deleted after 90 days unless converted; ERR_PLAN_REQUIRED when the account is below the Scale tier, on a trial or not an agency or platform account (error.meta.access says which), ERR_QUOTA_EXCEEDED when the month's pitch projects are used (error.meta.resets_on), ERR_INVALID_PARAM for more than 100 prompts or a domain the account tracks or pitched in the last 90 days. A prompt over 2,000 bytes returns ERR_INVALID_PARAM with error.meta.reason prompt_too_long before anything is created. Accounts billed per project type under a pricing agreement choose the project's type with project_type (such as core or lean; omitted, the account's default type), which sets its prompt cap and its price. The response lists same_domain_projects so an accidental duplicate is visible; it never blocks the create. Its prompts get their first answers within about 24 hours, as far as the account's allowance of AI answers for the cycle covers them; the rest run when the allowance resets. Idempotent via `external_identifier` (embed-enabled accounts only; replay returns 200 with the existing project). Requires a `read_write` scope API key.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let projectCreateRequest = ProjectCreateRequest(websiteUrl: "websiteUrl_example", name: "name_example", mainCountry: "mainCountry_example", mainLanguage: "mainLanguage_example", brandName: "brandName_example", description: "description_example", industry: ["industry_example"], businessModel: "businessModel_example", businessModelOther: "businessModelOther_example", targetAudience: "targetAudience_example", brandVoice: "brandVoice_example", goals: "goals_example", primaryProducts: ["primaryProducts_example"], matchingNames: ["matchingNames_example"], prompts: ["prompts_example"], collections: [ProjectCreateRequest_collections_inner(name: "name_example", prompts: ["prompts_example"])], competitors: [ProjectCreateRequest_competitors_inner(domain: "domain_example", brandName: "brandName_example", matchingNames: ["matchingNames_example"])], ownedMedia: ProjectCreateRequest_owned_media(youtubeChannelUrl: "youtubeChannelUrl_example", instagramProfileUrl: "instagramProfileUrl_example", facebookPageUrl: "facebookPageUrl_example", tiktokProfileUrl: "tiktokProfileUrl_example", appStoreUrl: "appStoreUrl_example", googlePlayUrl: "googlePlayUrl_example"), useSubdomain: false, weeklyEmailSubscribed: false, externalIdentifier: "externalIdentifier_example", executePromptsImmediately: false, pitch: false, projectType: "projectType_example") // ProjectCreateRequest | 

// Create a project (fast mode)
ProjectsAPI.createProject(projectCreateRequest: projectCreateRequest) { (response, error) in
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
 **projectCreateRequest** | [**ProjectCreateRequest**](ProjectCreateRequest.md) |  | 

### Return type

[**ProjectCreateResponse**](ProjectCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createProjectDraft**
```swift
    open class func createProjectDraft(createProjectDraftRequest: CreateProjectDraftRequest, completion: @escaping (_ data: ProjectDraftResponse?, _ error: Error?) -> Void)
```

Start a project draft (wizard step 1)

Start the multi-step project-creation wizard. Returns a draft_id plus AI suggestions (name, description, industry, brand aliases) for the URL. Cold URLs can take up to ~2 minutes to analyze; pass suggest=false to skip AI and respond instantly. Drafts expire after 24h. Requires a `read_write` scope API key.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let createProjectDraftRequest = createProjectDraft_request(websiteUrl: "websiteUrl_example", mainCountry: "mainCountry_example", mainLanguage: "mainLanguage_example", useSubdomain: false, suggest: false, executePromptsImmediately: false) // CreateProjectDraftRequest | 

// Start a project draft (wizard step 1)
ProjectsAPI.createProjectDraft(createProjectDraftRequest: createProjectDraftRequest) { (response, error) in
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
 **createProjectDraftRequest** | [**CreateProjectDraftRequest**](CreateProjectDraftRequest.md) |  | 

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteProject**
```swift
    open class func deleteProject(id: Int, completion: @escaping (_ data: ProjectDeleteResponse?, _ error: Error?) -> Void)
```

Delete a project

Deletes a project, like Delete Project in Project Settings. The project disappears at once from the app, GET /dimensions/projects and every other endpoint, and frees a project slot. For 14 days it can be restored in the app (Account Settings > Deleted projects; there is no restore endpoint); after that a background job deletes its prompts, answers, mentions, citations, sentiment, competitors and metrics history for good. API keys limited to it stop reaching it at once and reach it again if it is restored; once it is deleted for good they lose it, and a key left with no project is revoked. A project that is already being deleted, or that the key cannot see, answers ERR_PROJECT_NOT_FOUND. Requires an account-wide `read_write` scope API key: a key limited to some projects answers ERR_KEY_PROJECT_SCOPED. A team member needs permission to delete projects.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let id = 987 // Int | 

// Delete a project
ProjectsAPI.deleteProject(id: id) { (response, error) in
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
 **id** | **Int** |  | 

### Return type

[**ProjectDeleteResponse**](ProjectDeleteResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **finalizeProjectDraft**
```swift
    open class func finalizeProjectDraft(id: String, finalizeProjectDraftRequest: FinalizeProjectDraftRequest? = nil, completion: @escaping (_ data: Void?, _ error: Error?) -> Void)
```

Finalize a draft into a real project

Creates the project with all accumulated draft data (same effects as POST /projects). Idempotent: finalizing an already-finalized draft returns 200 with the existing project. Optional overrides: weekly_email_subscribed, execute_prompts_immediately.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let id = "id_example" // String | 
let finalizeProjectDraftRequest = finalizeProjectDraft_request(weeklyEmailSubscribed: false, executePromptsImmediately: false) // FinalizeProjectDraftRequest |  (optional)

// Finalize a draft into a real project
ProjectsAPI.finalizeProjectDraft(id: id, finalizeProjectDraftRequest: finalizeProjectDraftRequest) { (response, error) in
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
 **id** | **String** |  | 
 **finalizeProjectDraftRequest** | [**FinalizeProjectDraftRequest**](FinalizeProjectDraftRequest.md) |  | [optional] 

### Return type

Void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getProjectDetails**
```swift
    open class func getProjectDetails(id: Int, completion: @escaping (_ data: ProjectDetails?, _ error: Error?) -> Void)
```

Project details

Detailed info for one project: matching_names, additional_owned_domains, industry, business model, primary products, target audience, brand voice, locale, app store IDs, prompt_limit (the project's own prompt cap, null without one), project_type (the pricing agreement type the project is billed as, such as core or lean, null without one), stats (incl. prompts_by_brand_kind counts and prompts_available, how many prompts can still be added: the lower of the project's free slots and the account's remaining prompts, null when neither caps it), data_coverage (models, countries and languages with data), the status of each data connection (search_console, ai_traffic, agent_traffic) with the connect_url where the user connects it, and for a pitch project its pitch_expires_at and pitch_run (when it ran, the AI models it asked and how many answers arrived).

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let id = 987 // Int | 

// Project details
ProjectsAPI.getProjectDetails(id: id) { (response, error) in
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
 **id** | **Int** |  | 

### Return type

[**ProjectDetails**](ProjectDetails.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getProjectDraft**
```swift
    open class func getProjectDraft(id: String, includeSuggestions: Bool? = nil, completion: @escaping (_ data: ProjectDraftResponse?, _ error: Error?) -> Void)
```

Read a project draft

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let id = "id_example" // String | Draft id (draft_...)
let includeSuggestions = true // Bool | Cache-only: returns suggestions for the current step if already generated, never triggers AI (optional) (default to false)

// Read a project draft
ProjectsAPI.getProjectDraft(id: id, includeSuggestions: includeSuggestions) { (response, error) in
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
 **id** | **String** | Draft id (draft_...) | 
 **includeSuggestions** | **Bool** | Cache-only: returns suggestions for the current step if already generated, never triggers AI | [optional] [default to false]

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listLocales**
```swift
    open class func listLocales(projectId: Int, completion: @escaping (_ data: LocalesResponse?, _ error: Error?) -> Void)
```

List locales with data

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let projectId = 987 // Int | Project ID

// List locales with data
ProjectsAPI.listLocales(projectId: projectId) { (response, error) in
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

### Return type

[**LocalesResponse**](LocalesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listModels**
```swift
    open class func listModels(projectId: Int, completion: @escaping (_ data: ModelsResponse?, _ error: Error?) -> Void)
```

List models with data

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let projectId = 987 // Int | Project ID

// List models with data
ProjectsAPI.listModels(projectId: projectId) { (response, error) in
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

### Return type

[**ModelsResponse**](ModelsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listProjects**
```swift
    open class func listProjects(pitch: Pitch_listProjects? = nil, output: Output_listProjects? = nil, completion: @escaping (_ data: ListProjects200Response?, _ error: Error?) -> Void)
```

List projects

All projects accessible with your API key. Pitch projects, one-off snapshots deleted 90 days after they are created, are left out unless pitch is include or only.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let pitch = "pitch_example" // String | exclude (default) leaves pitch projects out, include lists them with the tracked projects, only lists pitch projects alone (optional) (default to .exclude)
let output = "output_example" // String | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

// List projects
ProjectsAPI.listProjects(pitch: pitch, output: output) { (response, error) in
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
 **pitch** | **String** | exclude (default) leaves pitch projects out, include lists them with the tracked projects, only lists pitch projects alone | [optional] [default to .exclude]
 **output** | **String** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] 

### Return type

[**ListProjects200Response**](ListProjects200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateProject**
```swift
    open class func updateProject(id: Int, updateProjectRequest: UpdateProjectRequest, completion: @escaping (_ data: ProjectUpdateResponse?, _ error: Error?) -> Void)
```

Update a project profile (Brand Book)

Updates the project name and profile, the same fields as Project Settings: name, brand_name, description, industry, business_model (plus business_model_other when it is OTHER), target_audience, brand_voice, goals, primary_products, matching_names, and the additional owned domains (additional_owned_domains). Send only the fields to change; unknown fields are rejected, and a request is applied whole or not at all. All seven Brand Book fields feed every GEO Writer task and prompt suggestions; only industry, description, and target_audience help Recommendations. A matching_names change re-runs mention/citation matching over the project history in the background, and an additional_owned_domains change reprocesses the past answers that cite an added or removed domain (rematching=true); further edits are rejected while that runs. Only the account owner can send additional_owned_domains: a team member key gets ERR_INSUFFICIENT_PERMISSION and nothing is applied. prompt_limit sets or (null) removes the project's own prompt cap, as in Account Settings > Prompt Limits. Only the account owner or a co-owner whose permissions grant Projects update can send it (Account Settings > Prompt Limits lets any co-owner change it; here a co-owner, like every team member, also needs Projects update): any other team member gets ERR_INSUFFICIENT_PERMISSION, and a key limited to some projects ERR_KEY_PROJECT_SCOPED, with nothing applied. A request that sends only prompt_limit is applied even while a rematch runs. project_type, for accounts billed per project type under a pricing agreement and sent on its own, moves the project to another of the account's types (such as core or lean): the new type's prompt cap applies at once and its price from the next renewal; it follows the prompt_limit rules on who may send it. pitch false, sent on its own, converts a pitch project into a tracked project, like Convert in the app: it keeps its answers and metrics, is no longer deleted, takes a project slot, and its prompts count against the prompt quota and run on the account's schedule from the next run. It cannot be undone and does not give back the month's pitch project. Converting needs the Projects update and create permissions (ERR_INSUFFICIENT_PERMISSION) and a key for the whole account (ERR_KEY_PROJECT_SCOPED); ERR_LIMIT_REACHED, with error.meta.limit, when the account has no project slot or prompts left or the project has more prompts or competitors than the plan allows per project, and ERR_INVALID_PARAM when the project is not a live pitch project. A pitch project's website, brand name, matching names, country, language and prompt limit (and name while it has no brand name) are fixed from creation: changing one returns ERR_INVALID_PARAM, so convert it with pitch false first. Requires a `read_write` scope API key.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let id = 987 // Int | 
let updateProjectRequest = updateProject_request(name: "name_example", brandName: "brandName_example", description: "description_example", industry: "industry_example", businessModel: "businessModel_example", businessModelOther: "businessModelOther_example", targetAudience: "targetAudience_example", brandVoice: "brandVoice_example", goals: "goals_example", primaryProducts: ["primaryProducts_example"], matchingNames: ["matchingNames_example"], additionalOwnedDomains: ["additionalOwnedDomains_example"], promptLimit: 123, projectType: "projectType_example", pitch: false) // UpdateProjectRequest | 

// Update a project profile (Brand Book)
ProjectsAPI.updateProject(id: id, updateProjectRequest: updateProjectRequest) { (response, error) in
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
 **id** | **Int** |  | 
 **updateProjectRequest** | [**UpdateProjectRequest**](UpdateProjectRequest.md) |  | 

### Return type

[**ProjectUpdateResponse**](ProjectUpdateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateProjectDraft**
```swift
    open class func updateProjectDraft(id: String, updateProjectDraftRequest: UpdateProjectDraftRequest, completion: @escaping (_ data: ProjectDraftResponse?, _ error: Error?) -> Void)
```

Submit a wizard step

Submit one step (details, prompts, competitors, owned_media). Strict forward gating: a step is only accepted when every previous step is complete (`ERR_DRAFT_STATE` otherwise); completed steps can be resubmitted. Responds with the updated draft plus AI suggestions for the next step.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import LLMPulse

let id = "id_example" // String | 
let updateProjectDraftRequest = updateProjectDraft_request(step: "step_example", name: "name_example", brandName: "brandName_example", description: "description_example", industry: ["industry_example"], matchingNames: ["matchingNames_example"], externalIdentifier: "externalIdentifier_example", prompts: ["prompts_example"], competitors: [123], youtubeChannelUrl: "youtubeChannelUrl_example", instagramProfileUrl: "instagramProfileUrl_example", facebookPageUrl: "facebookPageUrl_example", tiktokProfileUrl: "tiktokProfileUrl_example", appStoreUrl: "appStoreUrl_example", googlePlayUrl: "googlePlayUrl_example", suggest: false) // UpdateProjectDraftRequest | 

// Submit a wizard step
ProjectsAPI.updateProjectDraft(id: id, updateProjectDraftRequest: updateProjectDraftRequest) { (response, error) in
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
 **id** | **String** |  | 
 **updateProjectDraftRequest** | [**UpdateProjectDraftRequest**](UpdateProjectDraftRequest.md) |  | 

### Return type

[**ProjectDraftResponse**](ProjectDraftResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

