# SnmpAgentMib

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Mib** | Pointer to **string** | MIB text. | [optional] [readonly] 

## Methods

### NewSnmpAgentMib

`func NewSnmpAgentMib() *SnmpAgentMib`

NewSnmpAgentMib instantiates a new SnmpAgentMib object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSnmpAgentMibWithDefaults

`func NewSnmpAgentMibWithDefaults() *SnmpAgentMib`

NewSnmpAgentMibWithDefaults instantiates a new SnmpAgentMib object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *SnmpAgentMib) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *SnmpAgentMib) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *SnmpAgentMib) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *SnmpAgentMib) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetMib

`func (o *SnmpAgentMib) GetMib() string`

GetMib returns the Mib field if non-nil, zero value otherwise.

### GetMibOk

`func (o *SnmpAgentMib) GetMibOk() (*string, bool)`

GetMibOk returns a tuple with the Mib field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMib

`func (o *SnmpAgentMib) SetMib(v string)`

SetMib sets Mib field to given value.

### HasMib

`func (o *SnmpAgentMib) HasMib() bool`

HasMib returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


