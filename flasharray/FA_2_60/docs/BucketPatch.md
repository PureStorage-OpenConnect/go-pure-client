# BucketPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Destroyed** | Pointer to **bool** | If set to &#x60;true&#x60;, the bucket is destroyed. If set to &#x60;false&#x60;, the bucket is recovered.  | [optional] 
**Versioning** | Pointer to **string** | The versioning state for objects within the bucket. Valid values are &#x60;enabled&#x60; and &#x60;suspended&#x60;.  | [optional] 
**Workload** | Pointer to [**WorkloadConfigurationReferencePatch**](WorkloadConfigurationReferencePatch.md) |  | [optional] 
**ObjectLockConfig** | Pointer to [**ObjectLockConfigRequestBody**](ObjectLockConfigRequestBody.md) |  | [optional] 

## Methods

### NewBucketPatch

`func NewBucketPatch() *BucketPatch`

NewBucketPatch instantiates a new BucketPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBucketPatchWithDefaults

`func NewBucketPatchWithDefaults() *BucketPatch`

NewBucketPatchWithDefaults instantiates a new BucketPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDestroyed

`func (o *BucketPatch) GetDestroyed() bool`

GetDestroyed returns the Destroyed field if non-nil, zero value otherwise.

### GetDestroyedOk

`func (o *BucketPatch) GetDestroyedOk() (*bool, bool)`

GetDestroyedOk returns a tuple with the Destroyed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestroyed

`func (o *BucketPatch) SetDestroyed(v bool)`

SetDestroyed sets Destroyed field to given value.

### HasDestroyed

`func (o *BucketPatch) HasDestroyed() bool`

HasDestroyed returns a boolean if a field has been set.

### GetVersioning

`func (o *BucketPatch) GetVersioning() string`

GetVersioning returns the Versioning field if non-nil, zero value otherwise.

### GetVersioningOk

`func (o *BucketPatch) GetVersioningOk() (*string, bool)`

GetVersioningOk returns a tuple with the Versioning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersioning

`func (o *BucketPatch) SetVersioning(v string)`

SetVersioning sets Versioning field to given value.

### HasVersioning

`func (o *BucketPatch) HasVersioning() bool`

HasVersioning returns a boolean if a field has been set.

### GetWorkload

`func (o *BucketPatch) GetWorkload() WorkloadConfigurationReferencePatch`

GetWorkload returns the Workload field if non-nil, zero value otherwise.

### GetWorkloadOk

`func (o *BucketPatch) GetWorkloadOk() (*WorkloadConfigurationReferencePatch, bool)`

GetWorkloadOk returns a tuple with the Workload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkload

`func (o *BucketPatch) SetWorkload(v WorkloadConfigurationReferencePatch)`

SetWorkload sets Workload field to given value.

### HasWorkload

`func (o *BucketPatch) HasWorkload() bool`

HasWorkload returns a boolean if a field has been set.

### GetObjectLockConfig

`func (o *BucketPatch) GetObjectLockConfig() ObjectLockConfigRequestBody`

GetObjectLockConfig returns the ObjectLockConfig field if non-nil, zero value otherwise.

### GetObjectLockConfigOk

`func (o *BucketPatch) GetObjectLockConfigOk() (*ObjectLockConfigRequestBody, bool)`

GetObjectLockConfigOk returns a tuple with the ObjectLockConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectLockConfig

`func (o *BucketPatch) SetObjectLockConfig(v ObjectLockConfigRequestBody)`

SetObjectLockConfig sets ObjectLockConfig field to given value.

### HasObjectLockConfig

`func (o *BucketPatch) HasObjectLockConfig() bool`

HasObjectLockConfig returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


