# NvmeConfigNvmeStretchAllowOnlyWithFleet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | Pointer to **string** | The status reflects if volumes connected to non-dispersed hosts via NVMe are allowed to span arrays. For example, if the status is not &#x60;enabled&#x60;, then attempting to stretch a pod containing volumes connected to non-dispersed hosts via NVMe, or attempting to connect a volume in a stretch pod to a non-dispersed host via NVMe would fail. In order to enable non-dispersed hosts to connect via NVMe to volumes spanning arrays, certain metadata has to be synchronized across the fleet. Thus, while status is &#x60;enabled&#x60;, attempts to remove the array from the fleet will fail. Conversely, if the array can no longer reach the fleet, status will not reflect as &#x60;enabled&#x60;. Here are the possible values for status: &#x60;enabled&#x60; - Volumes connected to non-dispersed hosts via NVMe/TCP are allowed to span arrays. &#x60;enabling&#x60; - Request is still being processed. Volumes connected to non-dispersed hosts via NVMe are still not allowed to span arrays. &#x60;disabling&#x60; - Request is still being processed. Volumes connected to non-dispersed hosts via NVMe will now not be allowed to span arrays. &#x60;disabled&#x60; - Volumes connected to non-dispersed hosts via NVMe are not allowed to span arrays.  | [optional] 
**StatusDetails** | Pointer to **string** | Provides additional details about the status, if any. | [optional] 

## Methods

### NewNvmeConfigNvmeStretchAllowOnlyWithFleet

`func NewNvmeConfigNvmeStretchAllowOnlyWithFleet() *NvmeConfigNvmeStretchAllowOnlyWithFleet`

NewNvmeConfigNvmeStretchAllowOnlyWithFleet instantiates a new NvmeConfigNvmeStretchAllowOnlyWithFleet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNvmeConfigNvmeStretchAllowOnlyWithFleetWithDefaults

`func NewNvmeConfigNvmeStretchAllowOnlyWithFleetWithDefaults() *NvmeConfigNvmeStretchAllowOnlyWithFleet`

NewNvmeConfigNvmeStretchAllowOnlyWithFleetWithDefaults instantiates a new NvmeConfigNvmeStretchAllowOnlyWithFleet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetStatusDetails

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) GetStatusDetails() string`

GetStatusDetails returns the StatusDetails field if non-nil, zero value otherwise.

### GetStatusDetailsOk

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) GetStatusDetailsOk() (*string, bool)`

GetStatusDetailsOk returns a tuple with the StatusDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusDetails

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) SetStatusDetails(v string)`

SetStatusDetails sets StatusDetails field to given value.

### HasStatusDetails

`func (o *NvmeConfigNvmeStretchAllowOnlyWithFleet) HasStatusDetails() bool`

HasStatusDetails returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


