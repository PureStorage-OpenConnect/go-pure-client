# MmcAccessPolicyServerPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllFsShare** | Pointer to **string** | The pseudo share under which to display all file-systems. By default, it is set to \&quot;C$\&quot;. It must not be set to the name of an existing SMB share on the server. If set to &#x60;null&#x60; or empty string (\&quot;\&quot;), listing of file-systems and creation of shares on the server would not be allowed. If the mmc-access policy sets list_filesystems_and_create share permission to &#x60;Allow&#x60; for any of its rules, then clearing all_fs_share would not be allowed. Default value is \&quot;C$\&quot;. | [optional] 

## Methods

### NewMmcAccessPolicyServerPatch

`func NewMmcAccessPolicyServerPatch() *MmcAccessPolicyServerPatch`

NewMmcAccessPolicyServerPatch instantiates a new MmcAccessPolicyServerPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyServerPatchWithDefaults

`func NewMmcAccessPolicyServerPatchWithDefaults() *MmcAccessPolicyServerPatch`

NewMmcAccessPolicyServerPatchWithDefaults instantiates a new MmcAccessPolicyServerPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAllFsShare

`func (o *MmcAccessPolicyServerPatch) GetAllFsShare() string`

GetAllFsShare returns the AllFsShare field if non-nil, zero value otherwise.

### GetAllFsShareOk

`func (o *MmcAccessPolicyServerPatch) GetAllFsShareOk() (*string, bool)`

GetAllFsShareOk returns a tuple with the AllFsShare field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllFsShare

`func (o *MmcAccessPolicyServerPatch) SetAllFsShare(v string)`

SetAllFsShare sets AllFsShare field to given value.

### HasAllFsShare

`func (o *MmcAccessPolicyServerPatch) HasAllFsShare() bool`

HasAllFsShare returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


