# MmcAccessPolicyRuleSharesPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Delete** | Pointer to **string** | The state of the principal&#39;s access permission to delete existing SMB Shares via MMC. Valid values are &#x60;allow&#x60; and &#x60;null&#x60;. When not set, value is &#x60;null&#x60;. When allowed, the principal can delete existing SMB Shares via MMC Shares. If not set, the default is to not permit existing shares&#39; deletion on MMC. If set to &#x60;allow&#x60;, implicitly sets the List permission to &#x60;allow&#x60;. This is incompatible with explicitly setting the List permission to &#x60;null&#x60;. If set to an empty string (\&quot;\&quot;), the value will be cleared. Defaults to &#x60;null&#x60;.  | [optional] 
**List** | Pointer to **string** | The state of the principal&#39;s access permission to list shares via MMC. Valid values are &#x60;allow&#x60; and &#x60;null&#x60;. When not set, value is &#x60;null&#x60;. When allowed, the principal can list all shares via MMC. If not set, the default is to not permit listing shares on MMC. Setting this field to &#x60;null&#x60; is incompatible with explicitly setting any other share access permission to &#x60;allow&#x60; in the same rule. If set to an empty string (\&quot;\&quot;), the value will be cleared. Defaults to &#x60;null&#x60;.  | [optional] 
**ListFileSystemsAndCreate** | Pointer to **string** | The state of the principal&#39;s access permission to list file systems and create SMB Shares on them via MMC. Valid values are &#x60;allow&#x60; and &#x60;null&#x60;. When not set, value is &#x60;null&#x60;. When allowed, the principal can create SMB Shares via MMC Shares by listing all available file-systems. If not set, the default is to not permit listing file-systems on MMC, consequently block creation of SMB Shares as well. If set to &#x60;allow&#x60;, implicitly sets the List permission to &#x60;allow&#x60;. This is incompatible with explicitly setting the List permission to &#x60;null&#x60;. If set to an empty string (\&quot;\&quot;), the value will be cleared. Defaults to &#x60;null&#x60;.  | [optional] 
**Modify** | Pointer to **string** | The state of the principal&#39;s access permission to modify existing SMB Shares via MMC. Valid values are &#x60;allow&#x60; and &#x60;null&#x60;. When not set, value is &#x60;null&#x60;. If set to an empty string (\&quot;\&quot;), the value will be cleared. When allowed, the principal can modify SMB Shares via MMC Shares. If not set, the default is to not permit existing shares&#39; modification on MMC. If set to &#x60;allow&#x60;, implicitly sets the List permission to &#x60;allow&#x60;. This is incompatible with explicitly setting the List permission to &#x60;null&#x60;. Defaults to &#x60;null&#x60;.  | [optional] 

## Methods

### NewMmcAccessPolicyRuleSharesPatch

`func NewMmcAccessPolicyRuleSharesPatch() *MmcAccessPolicyRuleSharesPatch`

NewMmcAccessPolicyRuleSharesPatch instantiates a new MmcAccessPolicyRuleSharesPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyRuleSharesPatchWithDefaults

`func NewMmcAccessPolicyRuleSharesPatchWithDefaults() *MmcAccessPolicyRuleSharesPatch`

NewMmcAccessPolicyRuleSharesPatchWithDefaults instantiates a new MmcAccessPolicyRuleSharesPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDelete

`func (o *MmcAccessPolicyRuleSharesPatch) GetDelete() string`

GetDelete returns the Delete field if non-nil, zero value otherwise.

### GetDeleteOk

`func (o *MmcAccessPolicyRuleSharesPatch) GetDeleteOk() (*string, bool)`

GetDeleteOk returns a tuple with the Delete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelete

`func (o *MmcAccessPolicyRuleSharesPatch) SetDelete(v string)`

SetDelete sets Delete field to given value.

### HasDelete

`func (o *MmcAccessPolicyRuleSharesPatch) HasDelete() bool`

HasDelete returns a boolean if a field has been set.

### GetList

`func (o *MmcAccessPolicyRuleSharesPatch) GetList() string`

GetList returns the List field if non-nil, zero value otherwise.

### GetListOk

`func (o *MmcAccessPolicyRuleSharesPatch) GetListOk() (*string, bool)`

GetListOk returns a tuple with the List field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetList

`func (o *MmcAccessPolicyRuleSharesPatch) SetList(v string)`

SetList sets List field to given value.

### HasList

`func (o *MmcAccessPolicyRuleSharesPatch) HasList() bool`

HasList returns a boolean if a field has been set.

### GetListFileSystemsAndCreate

`func (o *MmcAccessPolicyRuleSharesPatch) GetListFileSystemsAndCreate() string`

GetListFileSystemsAndCreate returns the ListFileSystemsAndCreate field if non-nil, zero value otherwise.

### GetListFileSystemsAndCreateOk

`func (o *MmcAccessPolicyRuleSharesPatch) GetListFileSystemsAndCreateOk() (*string, bool)`

GetListFileSystemsAndCreateOk returns a tuple with the ListFileSystemsAndCreate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetListFileSystemsAndCreate

`func (o *MmcAccessPolicyRuleSharesPatch) SetListFileSystemsAndCreate(v string)`

SetListFileSystemsAndCreate sets ListFileSystemsAndCreate field to given value.

### HasListFileSystemsAndCreate

`func (o *MmcAccessPolicyRuleSharesPatch) HasListFileSystemsAndCreate() bool`

HasListFileSystemsAndCreate returns a boolean if a field has been set.

### GetModify

`func (o *MmcAccessPolicyRuleSharesPatch) GetModify() string`

GetModify returns the Modify field if non-nil, zero value otherwise.

### GetModifyOk

`func (o *MmcAccessPolicyRuleSharesPatch) GetModifyOk() (*string, bool)`

GetModifyOk returns a tuple with the Modify field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModify

`func (o *MmcAccessPolicyRuleSharesPatch) SetModify(v string)`

SetModify sets Modify field to given value.

### HasModify

`func (o *MmcAccessPolicyRuleSharesPatch) HasModify() bool`

HasModify returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


