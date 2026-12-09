# NvmeConfigPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestedNvmeStretchAllowOnlyWithFleetState** | Pointer to **string** | Values include &#x60;enable&#x60; and &#x60;disable&#x60;. If status is not &#x60;enabled&#x60;, patch &#x60;requested_nvme_stretch_allow_only_with_fleet_state&#x60; to &#x60;enable&#x60; to allow volumes connected via NVMe to non-dispersed hosts to span arrays. Note that attempts to remove the array from the fleet will fail if status is &#x60;enabled&#x60;. Patch &#x60;requested_nvme_stretch_allow_only_with_fleet_state&#x60; to &#x60;disable&#x60; to allow the array to be removed from the fleet, but as a result, volumes spanning arrays will no longer be allowed to connect via NVMe to non-dispersed hosts.  | [optional] 

## Methods

### NewNvmeConfigPatch

`func NewNvmeConfigPatch() *NvmeConfigPatch`

NewNvmeConfigPatch instantiates a new NvmeConfigPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNvmeConfigPatchWithDefaults

`func NewNvmeConfigPatchWithDefaults() *NvmeConfigPatch`

NewNvmeConfigPatchWithDefaults instantiates a new NvmeConfigPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRequestedNvmeStretchAllowOnlyWithFleetState

`func (o *NvmeConfigPatch) GetRequestedNvmeStretchAllowOnlyWithFleetState() string`

GetRequestedNvmeStretchAllowOnlyWithFleetState returns the RequestedNvmeStretchAllowOnlyWithFleetState field if non-nil, zero value otherwise.

### GetRequestedNvmeStretchAllowOnlyWithFleetStateOk

`func (o *NvmeConfigPatch) GetRequestedNvmeStretchAllowOnlyWithFleetStateOk() (*string, bool)`

GetRequestedNvmeStretchAllowOnlyWithFleetStateOk returns a tuple with the RequestedNvmeStretchAllowOnlyWithFleetState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedNvmeStretchAllowOnlyWithFleetState

`func (o *NvmeConfigPatch) SetRequestedNvmeStretchAllowOnlyWithFleetState(v string)`

SetRequestedNvmeStretchAllowOnlyWithFleetState sets RequestedNvmeStretchAllowOnlyWithFleetState field to given value.

### HasRequestedNvmeStretchAllowOnlyWithFleetState

`func (o *NvmeConfigPatch) HasRequestedNvmeStretchAllowOnlyWithFleetState() bool`

HasRequestedNvmeStretchAllowOnlyWithFleetState returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


