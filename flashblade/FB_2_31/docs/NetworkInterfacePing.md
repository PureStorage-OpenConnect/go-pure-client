# NetworkInterfacePing

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**ComponentName** | Pointer to **string** | Name of the component running the check. | [optional] [readonly] 
**Destination** | Pointer to **string** | The destination address or hostname provided in the request that the operation is run against.  | [optional] [readonly] 
**Details** | Pointer to **string** | Giant text block that contains raw output of the operation and a client needs to parse.  | [optional] [readonly] 
**Source** | Pointer to **string** | The address where the check starts. Can be a subnet or IP inside the subnet.  | [optional] [readonly] 

## Methods

### NewNetworkInterfacePing

`func NewNetworkInterfacePing() *NetworkInterfacePing`

NewNetworkInterfacePing instantiates a new NetworkInterfacePing object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworkInterfacePingWithDefaults

`func NewNetworkInterfacePingWithDefaults() *NetworkInterfacePing`

NewNetworkInterfacePingWithDefaults instantiates a new NetworkInterfacePing object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *NetworkInterfacePing) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *NetworkInterfacePing) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *NetworkInterfacePing) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *NetworkInterfacePing) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetComponentName

`func (o *NetworkInterfacePing) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *NetworkInterfacePing) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *NetworkInterfacePing) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.

### HasComponentName

`func (o *NetworkInterfacePing) HasComponentName() bool`

HasComponentName returns a boolean if a field has been set.

### GetDestination

`func (o *NetworkInterfacePing) GetDestination() string`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *NetworkInterfacePing) GetDestinationOk() (*string, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *NetworkInterfacePing) SetDestination(v string)`

SetDestination sets Destination field to given value.

### HasDestination

`func (o *NetworkInterfacePing) HasDestination() bool`

HasDestination returns a boolean if a field has been set.

### GetDetails

`func (o *NetworkInterfacePing) GetDetails() string`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *NetworkInterfacePing) GetDetailsOk() (*string, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *NetworkInterfacePing) SetDetails(v string)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *NetworkInterfacePing) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetSource

`func (o *NetworkInterfacePing) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *NetworkInterfacePing) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *NetworkInterfacePing) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *NetworkInterfacePing) HasSource() bool`

HasSource returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


