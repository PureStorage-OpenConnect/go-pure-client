# NvmeConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReferenceWithType**](FixedReferenceWithType.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Id** | Pointer to **string** | A globally unique, system-generated ID. The ID cannot be modified and cannot refer to another resource.  | [optional] [readonly] 
**Name** | Pointer to **string** | A user-specified name. The name must be locally unique and can be changed.  | [optional] 
**NvmeStretchAllowOnlyWithFleet** | Pointer to [**NvmeConfigNvmeStretchAllowOnlyWithFleet**](NvmeConfigNvmeStretchAllowOnlyWithFleet.md) |  | [optional] 
**RequestedNvmeStretchAllowOnlyWithFleetState** | Pointer to **string** | Values include &#x60;enable&#x60; and &#x60;disable&#x60;. If status is not &#x60;enabled&#x60;, patch &#x60;requested_nvme_stretch_allow_only_with_fleet_state&#x60; to &#x60;enable&#x60; to allow volumes connected via NVMe to non-dispersed hosts to span arrays. Note that attempts to remove the array from the fleet will fail if status is &#x60;enabled&#x60;. Patch &#x60;requested_nvme_stretch_allow_only_with_fleet_state&#x60; to &#x60;disable&#x60; to allow the array to be removed from the fleet, but as a result, volumes spanning arrays will no longer be allowed to connect via NVMe to non-dispersed hosts.  | [optional] 

## Methods

### NewNvmeConfig

`func NewNvmeConfig() *NvmeConfig`

NewNvmeConfig instantiates a new NvmeConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNvmeConfigWithDefaults

`func NewNvmeConfigWithDefaults() *NvmeConfig`

NewNvmeConfigWithDefaults instantiates a new NvmeConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *NvmeConfig) GetContext() FixedReferenceWithType`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *NvmeConfig) GetContextOk() (*FixedReferenceWithType, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *NvmeConfig) SetContext(v FixedReferenceWithType)`

SetContext sets Context field to given value.

### HasContext

`func (o *NvmeConfig) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetId

`func (o *NvmeConfig) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NvmeConfig) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NvmeConfig) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *NvmeConfig) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *NvmeConfig) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NvmeConfig) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NvmeConfig) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *NvmeConfig) HasName() bool`

HasName returns a boolean if a field has been set.

### GetNvmeStretchAllowOnlyWithFleet

`func (o *NvmeConfig) GetNvmeStretchAllowOnlyWithFleet() NvmeConfigNvmeStretchAllowOnlyWithFleet`

GetNvmeStretchAllowOnlyWithFleet returns the NvmeStretchAllowOnlyWithFleet field if non-nil, zero value otherwise.

### GetNvmeStretchAllowOnlyWithFleetOk

`func (o *NvmeConfig) GetNvmeStretchAllowOnlyWithFleetOk() (*NvmeConfigNvmeStretchAllowOnlyWithFleet, bool)`

GetNvmeStretchAllowOnlyWithFleetOk returns a tuple with the NvmeStretchAllowOnlyWithFleet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNvmeStretchAllowOnlyWithFleet

`func (o *NvmeConfig) SetNvmeStretchAllowOnlyWithFleet(v NvmeConfigNvmeStretchAllowOnlyWithFleet)`

SetNvmeStretchAllowOnlyWithFleet sets NvmeStretchAllowOnlyWithFleet field to given value.

### HasNvmeStretchAllowOnlyWithFleet

`func (o *NvmeConfig) HasNvmeStretchAllowOnlyWithFleet() bool`

HasNvmeStretchAllowOnlyWithFleet returns a boolean if a field has been set.

### GetRequestedNvmeStretchAllowOnlyWithFleetState

`func (o *NvmeConfig) GetRequestedNvmeStretchAllowOnlyWithFleetState() string`

GetRequestedNvmeStretchAllowOnlyWithFleetState returns the RequestedNvmeStretchAllowOnlyWithFleetState field if non-nil, zero value otherwise.

### GetRequestedNvmeStretchAllowOnlyWithFleetStateOk

`func (o *NvmeConfig) GetRequestedNvmeStretchAllowOnlyWithFleetStateOk() (*string, bool)`

GetRequestedNvmeStretchAllowOnlyWithFleetStateOk returns a tuple with the RequestedNvmeStretchAllowOnlyWithFleetState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedNvmeStretchAllowOnlyWithFleetState

`func (o *NvmeConfig) SetRequestedNvmeStretchAllowOnlyWithFleetState(v string)`

SetRequestedNvmeStretchAllowOnlyWithFleetState sets RequestedNvmeStretchAllowOnlyWithFleetState field to given value.

### HasRequestedNvmeStretchAllowOnlyWithFleetState

`func (o *NvmeConfig) HasRequestedNvmeStretchAllowOnlyWithFleetState() bool`

HasRequestedNvmeStretchAllowOnlyWithFleetState returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


