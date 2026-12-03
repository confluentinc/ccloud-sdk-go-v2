# \IntegrationsNotificationsV1Api

All URIs are relative to *https://api.confluent.cloud*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AuthorizeNotificationsV1PagerDutyOAuth**](IntegrationsNotificationsV1Api.md#AuthorizeNotificationsV1PagerDutyOAuth) | **Post** /notifications/v1/pagerduty/oauth:authorize | Start connecting a PagerDuty account
[**CallbackNotificationsV1PagerDutyOAuth**](IntegrationsNotificationsV1Api.md#CallbackNotificationsV1PagerDutyOAuth) | **Post** /notifications/v1/pagerduty/oauth:callback | Complete connecting a PagerDuty account
[**CreateIntegrationNotificationsV1PagerDutyOAuth**](IntegrationsNotificationsV1Api.md#CreateIntegrationNotificationsV1PagerDutyOAuth) | **Post** /notifications/v1/pagerduty/oauth:create-integration | Create a PagerDuty integration on a connected service
[**CreateNotificationsV1Integration**](IntegrationsNotificationsV1Api.md#CreateNotificationsV1Integration) | **Post** /notifications/v1/integrations | Create an Integration
[**DeleteNotificationsV1Integration**](IntegrationsNotificationsV1Api.md#DeleteNotificationsV1Integration) | **Delete** /notifications/v1/integrations/{id} | Delete an Integration
[**GetNotificationsV1Integration**](IntegrationsNotificationsV1Api.md#GetNotificationsV1Integration) | **Get** /notifications/v1/integrations/{id} | Read an Integration
[**ListNotificationsV1Integrations**](IntegrationsNotificationsV1Api.md#ListNotificationsV1Integrations) | **Get** /notifications/v1/integrations | Retrieve a list of integrations. Optionally filter by resource and resource type.
[**ListServicesNotificationsV1PagerDutyOAuth**](IntegrationsNotificationsV1Api.md#ListServicesNotificationsV1PagerDutyOAuth) | **Post** /notifications/v1/pagerduty/oauth:list-services | List the PagerDuty services the connected user can access
[**TestNotificationsV1Integration**](IntegrationsNotificationsV1Api.md#TestNotificationsV1Integration) | **Post** /notifications/v1/integrations:test | Test a Webhook, Slack, Microsoft Teams or PagerDuty integration
[**UpdateIntegrationNotificationsV1PagerDutyOAuth**](IntegrationsNotificationsV1Api.md#UpdateIntegrationNotificationsV1PagerDutyOAuth) | **Post** /notifications/v1/pagerduty/oauth:update-integration | Point an existing PagerDuty integration at a connected service
[**UpdateNotificationsV1Integration**](IntegrationsNotificationsV1Api.md#UpdateNotificationsV1Integration) | **Patch** /notifications/v1/integrations/{id} | Update an Integration



## AuthorizeNotificationsV1PagerDutyOAuth

> InlineResponse200 AuthorizeNotificationsV1PagerDutyOAuth(ctx).Execute()

Start connecting a PagerDuty account



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.AuthorizeNotificationsV1PagerDutyOAuth(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.AuthorizeNotificationsV1PagerDutyOAuth``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `AuthorizeNotificationsV1PagerDutyOAuth`: InlineResponse200
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.AuthorizeNotificationsV1PagerDutyOAuth`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiAuthorizeNotificationsV1PagerDutyOAuthRequest struct via the builder pattern


### Return type

[**InlineResponse200**](InlineResponse200.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CallbackNotificationsV1PagerDutyOAuth

> InlineResponse2001 CallbackNotificationsV1PagerDutyOAuth(ctx).InlineObject(inlineObject).Execute()

Complete connecting a PagerDuty account



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    inlineObject := *openapiclient.NewInlineObject("State_example") // InlineObject | 

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.CallbackNotificationsV1PagerDutyOAuth(context.Background()).InlineObject(inlineObject).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.CallbackNotificationsV1PagerDutyOAuth``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CallbackNotificationsV1PagerDutyOAuth`: InlineResponse2001
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.CallbackNotificationsV1PagerDutyOAuth`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCallbackNotificationsV1PagerDutyOAuthRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inlineObject** | [**InlineObject**](InlineObject.md) |  | 

### Return type

[**InlineResponse2001**](InlineResponse2001.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateIntegrationNotificationsV1PagerDutyOAuth

> NotificationsV1Integration CreateIntegrationNotificationsV1PagerDutyOAuth(ctx).InlineObject2(inlineObject2).Execute()

Create a PagerDuty integration on a connected service



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    inlineObject2 := *openapiclient.NewInlineObject2("OauthSession_example", "ServiceId_example", "DisplayName_example") // InlineObject2 | 

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.CreateIntegrationNotificationsV1PagerDutyOAuth(context.Background()).InlineObject2(inlineObject2).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.CreateIntegrationNotificationsV1PagerDutyOAuth``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateIntegrationNotificationsV1PagerDutyOAuth`: NotificationsV1Integration
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.CreateIntegrationNotificationsV1PagerDutyOAuth`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateIntegrationNotificationsV1PagerDutyOAuthRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inlineObject2** | [**InlineObject2**](InlineObject2.md) |  | 

### Return type

[**NotificationsV1Integration**](NotificationsV1Integration.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateNotificationsV1Integration

> NotificationsV1Integration CreateNotificationsV1Integration(ctx).NotificationsV1Integration(notificationsV1Integration).Execute()

Create an Integration



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    notificationsV1Integration := *openapiclient.NewNotificationsV1Integration() // NotificationsV1Integration |  (optional)

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.CreateNotificationsV1Integration(context.Background()).NotificationsV1Integration(notificationsV1Integration).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.CreateNotificationsV1Integration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateNotificationsV1Integration`: NotificationsV1Integration
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.CreateNotificationsV1Integration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateNotificationsV1IntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **notificationsV1Integration** | [**NotificationsV1Integration**](NotificationsV1Integration.md) |  | 

### Return type

[**NotificationsV1Integration**](notifications.v1.Integration.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteNotificationsV1Integration

> DeleteNotificationsV1Integration(ctx, id).Execute()

Delete an Integration



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | The unique identifier for the integration.

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.DeleteNotificationsV1Integration(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.DeleteNotificationsV1Integration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The unique identifier for the integration. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteNotificationsV1IntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetNotificationsV1Integration

> NotificationsV1Integration GetNotificationsV1Integration(ctx, id).Execute()

Read an Integration



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | The unique identifier for the integration.

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.GetNotificationsV1Integration(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.GetNotificationsV1Integration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetNotificationsV1Integration`: NotificationsV1Integration
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.GetNotificationsV1Integration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The unique identifier for the integration. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationsV1IntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**NotificationsV1Integration**](notifications.v1.Integration.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListNotificationsV1Integrations

> NotificationsV1IntegrationList ListNotificationsV1Integrations(ctx).Resource(resource).ResourceType(resourceType).PageSize(pageSize).PageToken(pageToken).Execute()

Retrieve a list of integrations. Optionally filter by resource and resource type.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    resource := "resource_example" // string | Confluent Cloud resource definition (optional)
    resourceType := "resourceType_example" // string | Confluent Cloud resource type (optional)
    pageSize := int32(56) // int32 | A pagination size for collection requests. (optional) (default to 100)
    pageToken := "pageToken_example" // string | An opaque pagination token for collection requests. (optional)

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.ListNotificationsV1Integrations(context.Background()).Resource(resource).ResourceType(resourceType).PageSize(pageSize).PageToken(pageToken).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.ListNotificationsV1Integrations``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListNotificationsV1Integrations`: NotificationsV1IntegrationList
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.ListNotificationsV1Integrations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListNotificationsV1IntegrationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resource** | **string** | Confluent Cloud resource definition | 
 **resourceType** | **string** | Confluent Cloud resource type | 
 **pageSize** | **int32** | A pagination size for collection requests. | [default to 100]
 **pageToken** | **string** | An opaque pagination token for collection requests. | 

### Return type

[**NotificationsV1IntegrationList**](notifications.v1.IntegrationList.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListServicesNotificationsV1PagerDutyOAuth

> InlineResponse2002 ListServicesNotificationsV1PagerDutyOAuth(ctx).InlineObject1(inlineObject1).Execute()

List the PagerDuty services the connected user can access



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    inlineObject1 := *openapiclient.NewInlineObject1("OauthSession_example") // InlineObject1 | 

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.ListServicesNotificationsV1PagerDutyOAuth(context.Background()).InlineObject1(inlineObject1).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.ListServicesNotificationsV1PagerDutyOAuth``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListServicesNotificationsV1PagerDutyOAuth`: InlineResponse2002
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.ListServicesNotificationsV1PagerDutyOAuth`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListServicesNotificationsV1PagerDutyOAuthRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inlineObject1** | [**InlineObject1**](InlineObject1.md) |  | 

### Return type

[**InlineResponse2002**](InlineResponse2002.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TestNotificationsV1Integration

> TestNotificationsV1Integration(ctx).NotificationsV1Integration(notificationsV1Integration).Execute()

Test a Webhook, Slack, Microsoft Teams or PagerDuty integration



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    notificationsV1Integration := *openapiclient.NewNotificationsV1Integration() // NotificationsV1Integration |  (optional)

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.TestNotificationsV1Integration(context.Background()).NotificationsV1Integration(notificationsV1Integration).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.TestNotificationsV1Integration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiTestNotificationsV1IntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **notificationsV1Integration** | [**NotificationsV1Integration**](NotificationsV1Integration.md) |  | 

### Return type

 (empty response body)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateIntegrationNotificationsV1PagerDutyOAuth

> NotificationsV1Integration UpdateIntegrationNotificationsV1PagerDutyOAuth(ctx).InlineObject3(inlineObject3).Execute()

Point an existing PagerDuty integration at a connected service



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    inlineObject3 := *openapiclient.NewInlineObject3("OauthSession_example", "IntegrationId_example", "ServiceId_example") // InlineObject3 | 

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.UpdateIntegrationNotificationsV1PagerDutyOAuth(context.Background()).InlineObject3(inlineObject3).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.UpdateIntegrationNotificationsV1PagerDutyOAuth``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateIntegrationNotificationsV1PagerDutyOAuth`: NotificationsV1Integration
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.UpdateIntegrationNotificationsV1PagerDutyOAuth`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateIntegrationNotificationsV1PagerDutyOAuthRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inlineObject3** | [**InlineObject3**](InlineObject3.md) |  | 

### Return type

[**NotificationsV1Integration**](NotificationsV1Integration.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateNotificationsV1Integration

> NotificationsV1Integration UpdateNotificationsV1Integration(ctx, id).NotificationsV1Integration(notificationsV1Integration).Execute()

Update an Integration



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "id_example" // string | The unique identifier for the integration.
    notificationsV1Integration := *openapiclient.NewNotificationsV1Integration() // NotificationsV1Integration |  (optional)

    configuration := openapiclient.NewConfiguration()
    api_client := openapiclient.NewAPIClient(configuration)
    resp, r, err := api_client.IntegrationsNotificationsV1Api.UpdateNotificationsV1Integration(context.Background(), id).NotificationsV1Integration(notificationsV1Integration).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsNotificationsV1Api.UpdateNotificationsV1Integration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateNotificationsV1Integration`: NotificationsV1Integration
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsNotificationsV1Api.UpdateNotificationsV1Integration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The unique identifier for the integration. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateNotificationsV1IntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **notificationsV1Integration** | [**NotificationsV1Integration**](NotificationsV1Integration.md) |  | 

### Return type

[**NotificationsV1Integration**](notifications.v1.Integration.md)

### Authorization

[cloud-api-key](../README.md#cloud-api-key), [confluent-sts-access-token](../README.md#confluent-sts-access-token), [confluent_auth](../README.md#confluent_auth), [global-api-key](../README.md#global-api-key)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

