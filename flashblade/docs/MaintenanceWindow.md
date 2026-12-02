# MaintenanceWindow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | A non-modifiable, globally unique ID chosen by the system.  | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the object (e.g., a file system or snapshot). | [optional] [readonly] 
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Created** | Pointer to **int64** | The maintenance window start time, measured in milliseconds since the UNIX epoch.  | [optional] [readonly] 
**Expires** | Pointer to **int64** | The maintenance window end time, measured in milliseconds since the UNIX epoch.  | [optional] [readonly] 

## Methods

### NewMaintenanceWindow

`func NewMaintenanceWindow() *MaintenanceWindow`

NewMaintenanceWindow instantiates a new MaintenanceWindow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMaintenanceWindowWithDefaults

`func NewMaintenanceWindowWithDefaults() *MaintenanceWindow`

NewMaintenanceWindowWithDefaults instantiates a new MaintenanceWindow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MaintenanceWindow) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MaintenanceWindow) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MaintenanceWindow) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *MaintenanceWindow) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *MaintenanceWindow) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MaintenanceWindow) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MaintenanceWindow) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MaintenanceWindow) HasName() bool`

HasName returns a boolean if a field has been set.

### GetContext

`func (o *MaintenanceWindow) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *MaintenanceWindow) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *MaintenanceWindow) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *MaintenanceWindow) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetCreated

`func (o *MaintenanceWindow) GetCreated() int64`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *MaintenanceWindow) GetCreatedOk() (*int64, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *MaintenanceWindow) SetCreated(v int64)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *MaintenanceWindow) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### GetExpires

`func (o *MaintenanceWindow) GetExpires() int64`

GetExpires returns the Expires field if non-nil, zero value otherwise.

### GetExpiresOk

`func (o *MaintenanceWindow) GetExpiresOk() (*int64, bool)`

GetExpiresOk returns a tuple with the Expires field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpires

`func (o *MaintenanceWindow) SetExpires(v int64)`

SetExpires sets Expires field to given value.

### HasExpires

`func (o *MaintenanceWindow) HasExpires() bool`

HasExpires returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


