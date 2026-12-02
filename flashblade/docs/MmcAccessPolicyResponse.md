# MmcAccessPolicyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]MmcAccessPolicy**](MmcAccessPolicy.md) | A list of MMC Access policy objects. | [optional] 

## Methods

### NewMmcAccessPolicyResponse

`func NewMmcAccessPolicyResponse() *MmcAccessPolicyResponse`

NewMmcAccessPolicyResponse instantiates a new MmcAccessPolicyResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMmcAccessPolicyResponseWithDefaults

`func NewMmcAccessPolicyResponseWithDefaults() *MmcAccessPolicyResponse`

NewMmcAccessPolicyResponseWithDefaults instantiates a new MmcAccessPolicyResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *MmcAccessPolicyResponse) GetItems() []MmcAccessPolicy`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *MmcAccessPolicyResponse) GetItemsOk() (*[]MmcAccessPolicy, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *MmcAccessPolicyResponse) SetItems(v []MmcAccessPolicy)`

SetItems sets Items field to given value.

### HasItems

`func (o *MmcAccessPolicyResponse) HasItems() bool`

HasItems returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


