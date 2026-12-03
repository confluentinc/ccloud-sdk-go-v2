# InlineObject2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OauthSession** | **string** | The &#x60;oauth_session&#x60; returned by the callback. | 
**ServiceId** | **string** | ID of the PagerDuty service to add the integration to, from &#x60;:list-services&#x60;. | 
**DisplayName** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewInlineObject2

`func NewInlineObject2(oauthSession string, serviceId string, displayName string, ) *InlineObject2`

NewInlineObject2 instantiates a new InlineObject2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject2WithDefaults

`func NewInlineObject2WithDefaults() *InlineObject2`

NewInlineObject2WithDefaults instantiates a new InlineObject2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOauthSession

`func (o *InlineObject2) GetOauthSession() string`

GetOauthSession returns the OauthSession field if non-nil, zero value otherwise.

### GetOauthSessionOk

`func (o *InlineObject2) GetOauthSessionOk() (*string, bool)`

GetOauthSessionOk returns a tuple with the OauthSession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthSession

`func (o *InlineObject2) SetOauthSession(v string)`

SetOauthSession sets OauthSession field to given value.


### GetServiceId

`func (o *InlineObject2) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *InlineObject2) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *InlineObject2) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### GetDisplayName

`func (o *InlineObject2) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *InlineObject2) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *InlineObject2) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.


### GetDescription

`func (o *InlineObject2) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *InlineObject2) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *InlineObject2) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *InlineObject2) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


