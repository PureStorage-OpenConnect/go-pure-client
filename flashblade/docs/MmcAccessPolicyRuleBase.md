# MmcAccessPolicyRuleBase

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | A non-modifiable, globally unique ID chosen by the system.  | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the object (e.g., a file system or snapshot). | [optional] [readonly] 
**Policy** | Pointer to [**FixedReference**](FixedReference.md) | The policy to which this rule belongs. | [optional] [readonly] 
**PolicyVersion** | Pointer to **string** | The policy&#39;s version. This can be used when updating the resource to ensure there aren&#39;t any updates to the policy since the resource was read.  | [optional] [readonly] 
**Principal** | Pointer to **string** | The user or group who is the subject of this rule, and optionally their domain. No validation or name resolution is attempted for this user or group.  | [optional] 
**Shares** | Pointer to [**MmcAccessPolicyRuleShares**](MmcAccessPolicyRuleShares.md) | The access permissions allowed for MMC Shares for the principal on which this rule applies to.  | [optional] 

## Methods

### NewMmcAccessPolicyRuleBase

`func NewMmcAccessPolicyRuleBase() *MmcAccessPolicyRuleBase`

NewMmcAccessPolicyRuleBase instantiates a new MmcAccessPolicyRuleBase object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyRuleBaseWithDefaults

`func NewMmcAccessPolicyRuleBaseWithDefaults() *MmcAccessPolicyRuleBase`

NewMmcAccessPolicyRuleBaseWithDefaults instantiates a new MmcAccessPolicyRuleBase object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MmcAccessPolicyRuleBase) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MmcAccessPolicyRuleBase) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MmcAccessPolicyRuleBase) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *MmcAccessPolicyRuleBase) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *MmcAccessPolicyRuleBase) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MmcAccessPolicyRuleBase) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MmcAccessPolicyRuleBase) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MmcAccessPolicyRuleBase) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPolicy

`func (o *MmcAccessPolicyRuleBase) GetPolicy() FixedReference`

GetPolicy returns the Policy field if non-nil, zero value otherwise.

### GetPolicyOk

`func (o *MmcAccessPolicyRuleBase) GetPolicyOk() (*FixedReference, bool)`

GetPolicyOk returns a tuple with the Policy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicy

`func (o *MmcAccessPolicyRuleBase) SetPolicy(v FixedReference)`

SetPolicy sets Policy field to given value.

### HasPolicy

`func (o *MmcAccessPolicyRuleBase) HasPolicy() bool`

HasPolicy returns a boolean if a field has been set.

### GetPolicyVersion

`func (o *MmcAccessPolicyRuleBase) GetPolicyVersion() string`

GetPolicyVersion returns the PolicyVersion field if non-nil, zero value otherwise.

### GetPolicyVersionOk

`func (o *MmcAccessPolicyRuleBase) GetPolicyVersionOk() (*string, bool)`

GetPolicyVersionOk returns a tuple with the PolicyVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyVersion

`func (o *MmcAccessPolicyRuleBase) SetPolicyVersion(v string)`

SetPolicyVersion sets PolicyVersion field to given value.

### HasPolicyVersion

`func (o *MmcAccessPolicyRuleBase) HasPolicyVersion() bool`

HasPolicyVersion returns a boolean if a field has been set.

### GetPrincipal

`func (o *MmcAccessPolicyRuleBase) GetPrincipal() string`

GetPrincipal returns the Principal field if non-nil, zero value otherwise.

### GetPrincipalOk

`func (o *MmcAccessPolicyRuleBase) GetPrincipalOk() (*string, bool)`

GetPrincipalOk returns a tuple with the Principal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipal

`func (o *MmcAccessPolicyRuleBase) SetPrincipal(v string)`

SetPrincipal sets Principal field to given value.

### HasPrincipal

`func (o *MmcAccessPolicyRuleBase) HasPrincipal() bool`

HasPrincipal returns a boolean if a field has been set.

### GetShares

`func (o *MmcAccessPolicyRuleBase) GetShares() MmcAccessPolicyRuleShares`

GetShares returns the Shares field if non-nil, zero value otherwise.

### GetSharesOk

`func (o *MmcAccessPolicyRuleBase) GetSharesOk() (*MmcAccessPolicyRuleShares, bool)`

GetSharesOk returns a tuple with the Shares field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShares

`func (o *MmcAccessPolicyRuleBase) SetShares(v MmcAccessPolicyRuleShares)`

SetShares sets Shares field to given value.

### HasShares

`func (o *MmcAccessPolicyRuleBase) HasShares() bool`

HasShares returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


