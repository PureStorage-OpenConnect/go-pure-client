# MmcAccessPolicyRuleWithContext

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Id** | Pointer to **string** | A non-modifiable, globally unique ID chosen by the system.  | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the object (e.g., a file system or snapshot). | [optional] [readonly] 
**Policy** | Pointer to [**FixedReference**](FixedReference.md) | The policy to which this rule belongs. | [optional] [readonly] 
**PolicyVersion** | Pointer to **string** | The policy&#39;s version. This can be used when updating the resource to ensure there aren&#39;t any updates to the policy since the resource was read.  | [optional] [readonly] 
**Principal** | Pointer to **string** | The user or group who is the subject of this rule, and optionally their domain. No validation or name resolution is attempted for this user or group.  | [optional] 
**Shares** | Pointer to [**MmcAccessPolicyRuleShares**](MmcAccessPolicyRuleShares.md) | The access permissions allowed for MMC Shares for the principal on which this rule applies to.  | [optional] 
**Index** | Pointer to **int32** | The index within the policy. The &#x60;index&#x60; indicates the order the rules are evaluated. NOTE: It is recommended to use the query param &#x60;before_rule_id&#x60; to do reordering to avoid concurrency issues, but changing &#x60;index&#x60; is also supported. &#x60;index&#x60; can not be changed if &#x60;before_rule_id&#x60; or &#x60;before_rule_name&#x60; are specified.  | [optional] 

## Methods

### NewMmcAccessPolicyRuleWithContext

`func NewMmcAccessPolicyRuleWithContext() *MmcAccessPolicyRuleWithContext`

NewMmcAccessPolicyRuleWithContext instantiates a new MmcAccessPolicyRuleWithContext object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyRuleWithContextWithDefaults

`func NewMmcAccessPolicyRuleWithContextWithDefaults() *MmcAccessPolicyRuleWithContext`

NewMmcAccessPolicyRuleWithContextWithDefaults instantiates a new MmcAccessPolicyRuleWithContext object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *MmcAccessPolicyRuleWithContext) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *MmcAccessPolicyRuleWithContext) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *MmcAccessPolicyRuleWithContext) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *MmcAccessPolicyRuleWithContext) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetId

`func (o *MmcAccessPolicyRuleWithContext) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MmcAccessPolicyRuleWithContext) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MmcAccessPolicyRuleWithContext) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *MmcAccessPolicyRuleWithContext) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *MmcAccessPolicyRuleWithContext) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MmcAccessPolicyRuleWithContext) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MmcAccessPolicyRuleWithContext) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MmcAccessPolicyRuleWithContext) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPolicy

`func (o *MmcAccessPolicyRuleWithContext) GetPolicy() FixedReference`

GetPolicy returns the Policy field if non-nil, zero value otherwise.

### GetPolicyOk

`func (o *MmcAccessPolicyRuleWithContext) GetPolicyOk() (*FixedReference, bool)`

GetPolicyOk returns a tuple with the Policy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicy

`func (o *MmcAccessPolicyRuleWithContext) SetPolicy(v FixedReference)`

SetPolicy sets Policy field to given value.

### HasPolicy

`func (o *MmcAccessPolicyRuleWithContext) HasPolicy() bool`

HasPolicy returns a boolean if a field has been set.

### GetPolicyVersion

`func (o *MmcAccessPolicyRuleWithContext) GetPolicyVersion() string`

GetPolicyVersion returns the PolicyVersion field if non-nil, zero value otherwise.

### GetPolicyVersionOk

`func (o *MmcAccessPolicyRuleWithContext) GetPolicyVersionOk() (*string, bool)`

GetPolicyVersionOk returns a tuple with the PolicyVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyVersion

`func (o *MmcAccessPolicyRuleWithContext) SetPolicyVersion(v string)`

SetPolicyVersion sets PolicyVersion field to given value.

### HasPolicyVersion

`func (o *MmcAccessPolicyRuleWithContext) HasPolicyVersion() bool`

HasPolicyVersion returns a boolean if a field has been set.

### GetPrincipal

`func (o *MmcAccessPolicyRuleWithContext) GetPrincipal() string`

GetPrincipal returns the Principal field if non-nil, zero value otherwise.

### GetPrincipalOk

`func (o *MmcAccessPolicyRuleWithContext) GetPrincipalOk() (*string, bool)`

GetPrincipalOk returns a tuple with the Principal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipal

`func (o *MmcAccessPolicyRuleWithContext) SetPrincipal(v string)`

SetPrincipal sets Principal field to given value.

### HasPrincipal

`func (o *MmcAccessPolicyRuleWithContext) HasPrincipal() bool`

HasPrincipal returns a boolean if a field has been set.

### GetShares

`func (o *MmcAccessPolicyRuleWithContext) GetShares() MmcAccessPolicyRuleShares`

GetShares returns the Shares field if non-nil, zero value otherwise.

### GetSharesOk

`func (o *MmcAccessPolicyRuleWithContext) GetSharesOk() (*MmcAccessPolicyRuleShares, bool)`

GetSharesOk returns a tuple with the Shares field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShares

`func (o *MmcAccessPolicyRuleWithContext) SetShares(v MmcAccessPolicyRuleShares)`

SetShares sets Shares field to given value.

### HasShares

`func (o *MmcAccessPolicyRuleWithContext) HasShares() bool`

HasShares returns a boolean if a field has been set.

### GetIndex

`func (o *MmcAccessPolicyRuleWithContext) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *MmcAccessPolicyRuleWithContext) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *MmcAccessPolicyRuleWithContext) SetIndex(v int32)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *MmcAccessPolicyRuleWithContext) HasIndex() bool`

HasIndex returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


