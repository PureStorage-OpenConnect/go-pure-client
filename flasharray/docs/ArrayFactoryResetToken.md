# ArrayFactoryResetToken

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | A globally unique, system-generated ID. The ID cannot be modified and cannot refer to another resource.  | [optional] [readonly] 
**Name** | Pointer to **string** | A user-specified name. The name must be locally unique and can be changed.  | [optional] 
**Context** | Pointer to [**FixedReferenceWithType**](FixedReferenceWithType.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Token** | Pointer to **int64** | A random number required as input to perform a factory reset of the array.  | [optional] [readonly] 

## Methods

### NewArrayFactoryResetToken

`func NewArrayFactoryResetToken() *ArrayFactoryResetToken`

NewArrayFactoryResetToken instantiates a new ArrayFactoryResetToken object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewArrayFactoryResetTokenWithDefaults

`func NewArrayFactoryResetTokenWithDefaults() *ArrayFactoryResetToken`

NewArrayFactoryResetTokenWithDefaults instantiates a new ArrayFactoryResetToken object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ArrayFactoryResetToken) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ArrayFactoryResetToken) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ArrayFactoryResetToken) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ArrayFactoryResetToken) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *ArrayFactoryResetToken) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ArrayFactoryResetToken) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ArrayFactoryResetToken) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ArrayFactoryResetToken) HasName() bool`

HasName returns a boolean if a field has been set.

### GetContext

`func (o *ArrayFactoryResetToken) GetContext() FixedReferenceWithType`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *ArrayFactoryResetToken) GetContextOk() (*FixedReferenceWithType, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *ArrayFactoryResetToken) SetContext(v FixedReferenceWithType)`

SetContext sets Context field to given value.

### HasContext

`func (o *ArrayFactoryResetToken) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetToken

`func (o *ArrayFactoryResetToken) GetToken() int64`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ArrayFactoryResetToken) GetTokenOk() (*int64, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ArrayFactoryResetToken) SetToken(v int64)`

SetToken sets Token field to given value.

### HasToken

`func (o *ArrayFactoryResetToken) HasToken() bool`

HasToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


