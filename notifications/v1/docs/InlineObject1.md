# InlineObject1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OauthSession** | **string** | The &#x60;oauth_session&#x60; returned by the callback. | 
**Query** | Pointer to **string** | Optional service name filter. | [optional] 
**PageSize** | Pointer to **int32** | Services per page. Ignored when &#x60;page_token&#x60; is set, since the token keeps the page size of the first request.  | [optional] [default to 50]
**PageToken** | Pointer to **string** | The &#x60;next_page_token&#x60; from the previous response, to fetch the next page. | [optional] 

## Methods

### NewInlineObject1

`func NewInlineObject1(oauthSession string, ) *InlineObject1`

NewInlineObject1 instantiates a new InlineObject1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInlineObject1WithDefaults

`func NewInlineObject1WithDefaults() *InlineObject1`

NewInlineObject1WithDefaults instantiates a new InlineObject1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOauthSession

`func (o *InlineObject1) GetOauthSession() string`

GetOauthSession returns the OauthSession field if non-nil, zero value otherwise.

### GetOauthSessionOk

`func (o *InlineObject1) GetOauthSessionOk() (*string, bool)`

GetOauthSessionOk returns a tuple with the OauthSession field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthSession

`func (o *InlineObject1) SetOauthSession(v string)`

SetOauthSession sets OauthSession field to given value.


### GetQuery

`func (o *InlineObject1) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *InlineObject1) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *InlineObject1) SetQuery(v string)`

SetQuery sets Query field to given value.

### HasQuery

`func (o *InlineObject1) HasQuery() bool`

HasQuery returns a boolean if a field has been set.

### GetPageSize

`func (o *InlineObject1) GetPageSize() int32`

GetPageSize returns the PageSize field if non-nil, zero value otherwise.

### GetPageSizeOk

`func (o *InlineObject1) GetPageSizeOk() (*int32, bool)`

GetPageSizeOk returns a tuple with the PageSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageSize

`func (o *InlineObject1) SetPageSize(v int32)`

SetPageSize sets PageSize field to given value.

### HasPageSize

`func (o *InlineObject1) HasPageSize() bool`

HasPageSize returns a boolean if a field has been set.

### GetPageToken

`func (o *InlineObject1) GetPageToken() string`

GetPageToken returns the PageToken field if non-nil, zero value otherwise.

### GetPageTokenOk

`func (o *InlineObject1) GetPageTokenOk() (*string, bool)`

GetPageTokenOk returns a tuple with the PageToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageToken

`func (o *InlineObject1) SetPageToken(v string)`

SetPageToken sets PageToken field to given value.

### HasPageToken

`func (o *InlineObject1) HasPageToken() bool`

HasPageToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


