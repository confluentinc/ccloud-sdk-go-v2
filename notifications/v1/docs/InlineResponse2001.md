# InlineResponse2001

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OauthSession** | **string** | Opaque, encrypted session handle. Do not parse or persist it. | 
**Region** | **string** | Service region of the connected PagerDuty account. | 
**ExpiresAt** | **time.Time** | Time after which the session is no longer usable. | 

## Methods

### NewInlineResponse2001

`func NewInlineResponse2001(oauthSession string, region string, expiresAt time.Time, ) *InlineResponse2001`

NewInlineResponse2001 instantiates a new InlineResponse2001 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineResponse2001WithDefaults

`func NewInlineResponse2001WithDefaults() *InlineResponse2001`

NewInlineResponse2001WithDefaults instantiates a new InlineResponse2001 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOauthSession

`func (o *InlineResponse2001) GetOauthSession() string`

GetOauthSession returns the OauthSession field if non-nil, zero value otherwise.

### GetOauthSessionOk

`func (o *InlineResponse2001) GetOauthSessionOk() (*string, bool)`

GetOauthSessionOk returns a tuple with the OauthSession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthSession

`func (o *InlineResponse2001) SetOauthSession(v string)`

SetOauthSession sets OauthSession field to given value.


### GetRegion

`func (o *InlineResponse2001) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *InlineResponse2001) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *InlineResponse2001) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetExpiresAt

`func (o *InlineResponse2001) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *InlineResponse2001) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *InlineResponse2001) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


