# MmcAccessPolicyMember

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**AllFsShare** | Pointer to **string** | The psuedo share under which to display all file-systems. By default, it is set to \&quot;C$\&quot;. It must not be set to the name of an existing SMB share on the server. If set to &#x60;null&#x60;, listing of file-systems and creation of shares on the server would not be allowed. Default value is \&quot;C$\&quot;. | [optional] 
**Member** | Pointer to [**FixedReference**](FixedReference.md) | The reference to the resource targeted by the policy. | [optional] 
**Policy** | Pointer to [**FixedReference**](FixedReference.md) | The reference to the policy. | [optional] 

## Methods

### NewMmcAccessPolicyMember

`func NewMmcAccessPolicyMember() *MmcAccessPolicyMember`

NewMmcAccessPolicyMember instantiates a new MmcAccessPolicyMember object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyMemberWithDefaults

`func NewMmcAccessPolicyMemberWithDefaults() *MmcAccessPolicyMember`

NewMmcAccessPolicyMemberWithDefaults instantiates a new MmcAccessPolicyMember object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *MmcAccessPolicyMember) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *MmcAccessPolicyMember) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *MmcAccessPolicyMember) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *MmcAccessPolicyMember) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetAllFsShare

`func (o *MmcAccessPolicyMember) GetAllFsShare() string`

GetAllFsShare returns the AllFsShare field if non-nil, zero value otherwise.

### GetAllFsShareOk

`func (o *MmcAccessPolicyMember) GetAllFsShareOk() (*string, bool)`

GetAllFsShareOk returns a tuple with the AllFsShare field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllFsShare

`func (o *MmcAccessPolicyMember) SetAllFsShare(v string)`

SetAllFsShare sets AllFsShare field to given value.

### HasAllFsShare

`func (o *MmcAccessPolicyMember) HasAllFsShare() bool`

HasAllFsShare returns a boolean if a field has been set.

### GetMember

`func (o *MmcAccessPolicyMember) GetMember() FixedReference`

GetMember returns the Member field if non-nil, zero value otherwise.

### GetMemberOk

`func (o *MmcAccessPolicyMember) GetMemberOk() (*FixedReference, bool)`

GetMemberOk returns a tuple with the Member field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMember

`func (o *MmcAccessPolicyMember) SetMember(v FixedReference)`

SetMember sets Member field to given value.

### HasMember

`func (o *MmcAccessPolicyMember) HasMember() bool`

HasMember returns a boolean if a field has been set.

### GetPolicy

`func (o *MmcAccessPolicyMember) GetPolicy() FixedReference`

GetPolicy returns the Policy field if non-nil, zero value otherwise.

### GetPolicyOk

`func (o *MmcAccessPolicyMember) GetPolicyOk() (*FixedReference, bool)`

GetPolicyOk returns a tuple with the Policy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicy

`func (o *MmcAccessPolicyMember) SetPolicy(v FixedReference)`

SetPolicy sets Policy field to given value.

### HasPolicy

`func (o *MmcAccessPolicyMember) HasPolicy() bool`

HasPolicy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


