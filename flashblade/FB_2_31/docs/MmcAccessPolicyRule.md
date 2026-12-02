# MmcAccessPolicyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | A non-modifiable, globally unique ID chosen by the system.  | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the object (e.g., a file system or snapshot). | [optional] [readonly] 
**Policy** | Pointer to [**FixedReference**](FixedReference.md) | The policy to which this rule belongs. | [optional] [readonly] 
**PolicyVersion** | Pointer to **string** | The policy&#39;s version. This can be used when updating the resource to ensure there aren&#39;t any updates to the policy since the resource was read.  | [optional] [readonly] 
**Principal** | Pointer to **string** | The user or group who is the subject of this rule, and optionally their domain. No validation or name resolution is attempted for this user or group.  | [optional] 
**Shares** | Pointer to [**MmcAccessPolicyRuleShares**](MmcAccessPolicyRuleShares.md) | The access permissions allowed for MMC Shares for the principal on which this rule applies to.  | [optional] 
**Index** | Pointer to **int32** | The index within the policy. The &#x60;index&#x60; indicates the order the rules are evaluated. NOTE: It is recommended to use the query param &#x60;before_rule_id&#x60; to do reordering to avoid concurrency issues, but changing &#x60;index&#x60; is also supported. &#x60;index&#x60; can not be changed if &#x60;before_rule_id&#x60; or &#x60;before_rule_name&#x60; are specified.  | [optional] 

## Methods

### NewMmcAccessPolicyRule

`func NewMmcAccessPolicyRule() *MmcAccessPolicyRule`

NewMmcAccessPolicyRule instantiates a new MmcAccessPolicyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyRuleWithDefaults

`func NewMmcAccessPolicyRuleWithDefaults() *MmcAccessPolicyRule`

NewMmcAccessPolicyRuleWithDefaults instantiates a new MmcAccessPolicyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MmcAccessPolicyRule) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MmcAccessPolicyRule) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MmcAccessPolicyRule) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *MmcAccessPolicyRule) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *MmcAccessPolicyRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MmcAccessPolicyRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MmcAccessPolicyRule) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MmcAccessPolicyRule) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPolicy

`func (o *MmcAccessPolicyRule) GetPolicy() FixedReference`

GetPolicy returns the Policy field if non-nil, zero value otherwise.

### GetPolicyOk

`func (o *MmcAccessPolicyRule) GetPolicyOk() (*FixedReference, bool)`

GetPolicyOk returns a tuple with the Policy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicy

`func (o *MmcAccessPolicyRule) SetPolicy(v FixedReference)`

SetPolicy sets Policy field to given value.

### HasPolicy

`func (o *MmcAccessPolicyRule) HasPolicy() bool`

HasPolicy returns a boolean if a field has been set.

### GetPolicyVersion

`func (o *MmcAccessPolicyRule) GetPolicyVersion() string`

GetPolicyVersion returns the PolicyVersion field if non-nil, zero value otherwise.

### GetPolicyVersionOk

`func (o *MmcAccessPolicyRule) GetPolicyVersionOk() (*string, bool)`

GetPolicyVersionOk returns a tuple with the PolicyVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyVersion

`func (o *MmcAccessPolicyRule) SetPolicyVersion(v string)`

SetPolicyVersion sets PolicyVersion field to given value.

### HasPolicyVersion

`func (o *MmcAccessPolicyRule) HasPolicyVersion() bool`

HasPolicyVersion returns a boolean if a field has been set.

### GetPrincipal

`func (o *MmcAccessPolicyRule) GetPrincipal() string`

GetPrincipal returns the Principal field if non-nil, zero value otherwise.

### GetPrincipalOk

`func (o *MmcAccessPolicyRule) GetPrincipalOk() (*string, bool)`

GetPrincipalOk returns a tuple with the Principal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipal

`func (o *MmcAccessPolicyRule) SetPrincipal(v string)`

SetPrincipal sets Principal field to given value.

### HasPrincipal

`func (o *MmcAccessPolicyRule) HasPrincipal() bool`

HasPrincipal returns a boolean if a field has been set.

### GetShares

`func (o *MmcAccessPolicyRule) GetShares() MmcAccessPolicyRuleShares`

GetShares returns the Shares field if non-nil, zero value otherwise.

### GetSharesOk

`func (o *MmcAccessPolicyRule) GetSharesOk() (*MmcAccessPolicyRuleShares, bool)`

GetSharesOk returns a tuple with the Shares field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShares

`func (o *MmcAccessPolicyRule) SetShares(v MmcAccessPolicyRuleShares)`

SetShares sets Shares field to given value.

### HasShares

`func (o *MmcAccessPolicyRule) HasShares() bool`

HasShares returns a boolean if a field has been set.

### GetIndex

`func (o *MmcAccessPolicyRule) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *MmcAccessPolicyRule) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *MmcAccessPolicyRule) SetIndex(v int32)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *MmcAccessPolicyRule) HasIndex() bool`

HasIndex returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


