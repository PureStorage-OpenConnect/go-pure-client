# MmcAccessPolicyRulePost

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | A non-modifiable, globally unique ID chosen by the system.  | [optional] [readonly] 
**Name** | Pointer to **string** | Name of the object (e.g., a file system or snapshot). | [optional] [readonly] 
**Principal** | Pointer to **string** | The user or group who is the subject of this rule, and optionally their domain. No validation or name resolution is attempted for this user or group.  | [optional] 
**Shares** | Pointer to [**MmcAccessPolicyRuleShares**](MmcAccessPolicyRuleShares.md) | The access permissions allowed for MMC Shares for the principal on which this rule applies to.  | [optional] 

## Methods

### NewMmcAccessPolicyRulePost

`func NewMmcAccessPolicyRulePost() *MmcAccessPolicyRulePost`

NewMmcAccessPolicyRulePost instantiates a new MmcAccessPolicyRulePost object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyRulePostWithDefaults

`func NewMmcAccessPolicyRulePostWithDefaults() *MmcAccessPolicyRulePost`

NewMmcAccessPolicyRulePostWithDefaults instantiates a new MmcAccessPolicyRulePost object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MmcAccessPolicyRulePost) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MmcAccessPolicyRulePost) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MmcAccessPolicyRulePost) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *MmcAccessPolicyRulePost) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *MmcAccessPolicyRulePost) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MmcAccessPolicyRulePost) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MmcAccessPolicyRulePost) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MmcAccessPolicyRulePost) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPrincipal

`func (o *MmcAccessPolicyRulePost) GetPrincipal() string`

GetPrincipal returns the Principal field if non-nil, zero value otherwise.

### GetPrincipalOk

`func (o *MmcAccessPolicyRulePost) GetPrincipalOk() (*string, bool)`

GetPrincipalOk returns a tuple with the Principal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrincipal

`func (o *MmcAccessPolicyRulePost) SetPrincipal(v string)`

SetPrincipal sets Principal field to given value.

### HasPrincipal

`func (o *MmcAccessPolicyRulePost) HasPrincipal() bool`

HasPrincipal returns a boolean if a field has been set.

### GetShares

`func (o *MmcAccessPolicyRulePost) GetShares() MmcAccessPolicyRuleShares`

GetShares returns the Shares field if non-nil, zero value otherwise.

### GetSharesOk

`func (o *MmcAccessPolicyRulePost) GetSharesOk() (*MmcAccessPolicyRuleShares, bool)`

GetSharesOk returns a tuple with the Shares field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShares

`func (o *MmcAccessPolicyRulePost) SetShares(v MmcAccessPolicyRuleShares)`

SetShares sets Shares field to given value.

### HasShares

`func (o *MmcAccessPolicyRulePost) HasShares() bool`

HasShares returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


