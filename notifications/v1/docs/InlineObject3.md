# InlineObject3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OauthSession** | **string** | The &#x60;oauth_session&#x60; returned by the callback. | 
**IntegrationId** | **string** | ID of the existing PagerDuty integration to update. | 
**ServiceId** | **string** | ID of the PagerDuty service to add the integration to, from &#x60;:list-services&#x60;. | 
**DisplayName** | Pointer to **string** | New display name. Omit it to keep the current one. | [optional] 

## Methods

### NewInlineObject3

`func NewInlineObject3(oauthSession string, integrationId string, serviceId string, ) *InlineObject3`

NewInlineObject3 instantiates a new InlineObject3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject3WithDefaults

`func NewInlineObject3WithDefaults() *InlineObject3`

NewInlineObject3WithDefaults instantiates a new InlineObject3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOauthSession

`func (o *InlineObject3) GetOauthSession() string`

GetOauthSession returns the OauthSession field if non-nil, zero value otherwise.

### GetOauthSessionOk

`func (o *InlineObject3) GetOauthSessionOk() (*string, bool)`

GetOauthSessionOk returns a tuple with the OauthSession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthSession

`func (o *InlineObject3) SetOauthSession(v string)`

SetOauthSession sets OauthSession field to given value.


### GetIntegrationId

`func (o *InlineObject3) GetIntegrationId() string`

GetIntegrationId returns the IntegrationId field if non-nil, zero value otherwise.

### GetIntegrationIdOk

`func (o *InlineObject3) GetIntegrationIdOk() (*string, bool)`

GetIntegrationIdOk returns a tuple with the IntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrationId

`func (o *InlineObject3) SetIntegrationId(v string)`

SetIntegrationId sets IntegrationId field to given value.


### GetServiceId

`func (o *InlineObject3) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *InlineObject3) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *InlineObject3) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### GetDisplayName

`func (o *InlineObject3) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *InlineObject3) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *InlineObject3) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.

### HasDisplayName

`func (o *InlineObject3) HasDisplayName() bool`

HasDisplayName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


