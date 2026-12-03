# NotificationsV1PagerDutyTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** | Integration Type | 
**IntegrationKey** | **string** | PagerDuty Events API v2 integration key (routing key) for the target service. Write-only: accepted on create and update, never returned in responses.  | 
**Region** | **string** | The PagerDuty region hosting the integration. PagerDuty exposes no way to auto-detect a routing key&#39;s region, so it must be selected explicitly.  | 

## Methods

### NewNotificationsV1PagerDutyTarget

`func NewNotificationsV1PagerDutyTarget(kind string, integrationKey string, region string, ) *NotificationsV1PagerDutyTarget`

NewNotificationsV1PagerDutyTarget instantiates a new NotificationsV1PagerDutyTarget object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationsV1PagerDutyTargetWithDefaults

`func NewNotificationsV1PagerDutyTargetWithDefaults() *NotificationsV1PagerDutyTarget`

NewNotificationsV1PagerDutyTargetWithDefaults instantiates a new NotificationsV1PagerDutyTarget object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *NotificationsV1PagerDutyTarget) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *NotificationsV1PagerDutyTarget) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *NotificationsV1PagerDutyTarget) SetKind(v string)`

SetKind sets Kind field to given value.


### GetIntegrationKey

`func (o *NotificationsV1PagerDutyTarget) GetIntegrationKey() string`

GetIntegrationKey returns the IntegrationKey field if non-nil, zero value otherwise.

### GetIntegrationKeyOk

`func (o *NotificationsV1PagerDutyTarget) GetIntegrationKeyOk() (*string, bool)`

GetIntegrationKeyOk returns a tuple with the IntegrationKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntegrationKey

`func (o *NotificationsV1PagerDutyTarget) SetIntegrationKey(v string)`

SetIntegrationKey sets IntegrationKey field to given value.


### GetRegion

`func (o *NotificationsV1PagerDutyTarget) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *NotificationsV1PagerDutyTarget) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *NotificationsV1PagerDutyTarget) SetRegion(v string)`

SetRegion sets Region field to given value.



### AsNotificationsV1Target

`func (s *NotificationsV1PagerDutyTarget) AsNotificationsV1Target() NotificationsV1Target`

Convenience method to wrap this instance of NotificationsV1PagerDutyTarget in NotificationsV1Target

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


