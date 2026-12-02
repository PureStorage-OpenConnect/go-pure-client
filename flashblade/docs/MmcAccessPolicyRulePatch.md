# MmcAccessPolicyRulePatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Shares** | Pointer to [**MmcAccessPolicyRuleSharesPatch**](MmcAccessPolicyRuleSharesPatch.md) | The access permissions allowed for MMC Shares for the principal on which this rule applies to.  | [optional] 

## Methods

### NewMmcAccessPolicyRulePatch

`func NewMmcAccessPolicyRulePatch() *MmcAccessPolicyRulePatch`

NewMmcAccessPolicyRulePatch instantiates a new MmcAccessPolicyRulePatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyRulePatchWithDefaults

`func NewMmcAccessPolicyRulePatchWithDefaults() *MmcAccessPolicyRulePatch`

NewMmcAccessPolicyRulePatchWithDefaults instantiates a new MmcAccessPolicyRulePatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetShares

`func (o *MmcAccessPolicyRulePatch) GetShares() MmcAccessPolicyRuleSharesPatch`

GetShares returns the Shares field if non-nil, zero value otherwise.

### GetSharesOk

`func (o *MmcAccessPolicyRulePatch) GetSharesOk() (*MmcAccessPolicyRuleSharesPatch, bool)`

GetSharesOk returns a tuple with the Shares field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShares

`func (o *MmcAccessPolicyRulePatch) SetShares(v MmcAccessPolicyRuleSharesPatch)`

SetShares sets Shares field to given value.

### HasShares

`func (o *MmcAccessPolicyRulePatch) HasShares() bool`

HasShares returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


