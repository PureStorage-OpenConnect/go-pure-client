# FileSystemSnapshotPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | A globally unique, system-generated ID. The ID cannot be modified and cannot refer to another resource.  | [optional] [readonly] 
**Name** | Pointer to **string** | A user-specified name. The name must be locally unique and can be changed.  | [optional] 
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Created** | Pointer to **int64** | Creation timestamp of the object. | [optional] [readonly] 
**Destroyed** | Pointer to **bool** | Is the file system snapshot destroyed? Set to &#x60;true&#x60; to destroy the snapshot, or &#x60;false&#x60; to recover a destroyed snapshot.  | [optional] 
**Owner** | Pointer to [**FixedReference**](FixedReference.md) | A reference to the file system that owns this snapshot. If the owner is destroyed, this will be destroyed.  | [optional] 
**OwnerDestroyed** | Pointer to **bool** | Is the owning file system destroyed? | [optional] [readonly] 
**Policies** | Pointer to [**[]FixedLocationReference**](FixedLocationReference.md) | An array of references to the associated policies. | [optional] [readonly] 
**Policy** | Pointer to [**FixedLocationReference**](FixedLocationReference.md) | A reference to the associated policy that drives the behavior of the snapshot.  | [optional] 
**Source** | Pointer to [**FixedLocationReference**](FixedLocationReference.md) | A reference to the file system that was the source of the data in this snapshot. Normally this is the same as the owner, but if the snapshot is replicated, the source is the original file system.  | [optional] 
**Suffix** | Pointer to **string** | The suffix of the snapshot, e.g., &#x60;snap1&#x60;. | [optional] [readonly] 
**TimeRemaining** | Pointer to **int64** | Time in milliseconds before the file system snapshot is eradicated. &#x60;null&#x60; for policy-based snapshots and manual snapshots without keep_for.  | [optional] [readonly] 
**KeepFor** | Pointer to **int64** | The amount of time to keep the snapshots, in milliseconds. Can only be set on snapshots that are not managed by any snapshot policy. Set to &#x60;-1&#x60; to clear the &#x60;keep_for&#x60; value.  | [optional] 

## Methods

### NewFileSystemSnapshotPatch

`func NewFileSystemSnapshotPatch() *FileSystemSnapshotPatch`

NewFileSystemSnapshotPatch instantiates a new FileSystemSnapshotPatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileSystemSnapshotPatchWithDefaults

`func NewFileSystemSnapshotPatchWithDefaults() *FileSystemSnapshotPatch`

NewFileSystemSnapshotPatchWithDefaults instantiates a new FileSystemSnapshotPatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FileSystemSnapshotPatch) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FileSystemSnapshotPatch) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FileSystemSnapshotPatch) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *FileSystemSnapshotPatch) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *FileSystemSnapshotPatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FileSystemSnapshotPatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FileSystemSnapshotPatch) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *FileSystemSnapshotPatch) HasName() bool`

HasName returns a boolean if a field has been set.

### GetContext

`func (o *FileSystemSnapshotPatch) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *FileSystemSnapshotPatch) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *FileSystemSnapshotPatch) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *FileSystemSnapshotPatch) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetCreated

`func (o *FileSystemSnapshotPatch) GetCreated() int64`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *FileSystemSnapshotPatch) GetCreatedOk() (*int64, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *FileSystemSnapshotPatch) SetCreated(v int64)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *FileSystemSnapshotPatch) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### GetDestroyed

`func (o *FileSystemSnapshotPatch) GetDestroyed() bool`

GetDestroyed returns the Destroyed field if non-nil, zero value otherwise.

### GetDestroyedOk

`func (o *FileSystemSnapshotPatch) GetDestroyedOk() (*bool, bool)`

GetDestroyedOk returns a tuple with the Destroyed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestroyed

`func (o *FileSystemSnapshotPatch) SetDestroyed(v bool)`

SetDestroyed sets Destroyed field to given value.

### HasDestroyed

`func (o *FileSystemSnapshotPatch) HasDestroyed() bool`

HasDestroyed returns a boolean if a field has been set.

### GetOwner

`func (o *FileSystemSnapshotPatch) GetOwner() FixedReference`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *FileSystemSnapshotPatch) GetOwnerOk() (*FixedReference, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *FileSystemSnapshotPatch) SetOwner(v FixedReference)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *FileSystemSnapshotPatch) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### GetOwnerDestroyed

`func (o *FileSystemSnapshotPatch) GetOwnerDestroyed() bool`

GetOwnerDestroyed returns the OwnerDestroyed field if non-nil, zero value otherwise.

### GetOwnerDestroyedOk

`func (o *FileSystemSnapshotPatch) GetOwnerDestroyedOk() (*bool, bool)`

GetOwnerDestroyedOk returns a tuple with the OwnerDestroyed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnerDestroyed

`func (o *FileSystemSnapshotPatch) SetOwnerDestroyed(v bool)`

SetOwnerDestroyed sets OwnerDestroyed field to given value.

### HasOwnerDestroyed

`func (o *FileSystemSnapshotPatch) HasOwnerDestroyed() bool`

HasOwnerDestroyed returns a boolean if a field has been set.

### GetPolicies

`func (o *FileSystemSnapshotPatch) GetPolicies() []FixedLocationReference`

GetPolicies returns the Policies field if non-nil, zero value otherwise.

### GetPoliciesOk

`func (o *FileSystemSnapshotPatch) GetPoliciesOk() (*[]FixedLocationReference, bool)`

GetPoliciesOk returns a tuple with the Policies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicies

`func (o *FileSystemSnapshotPatch) SetPolicies(v []FixedLocationReference)`

SetPolicies sets Policies field to given value.

### HasPolicies

`func (o *FileSystemSnapshotPatch) HasPolicies() bool`

HasPolicies returns a boolean if a field has been set.

### GetPolicy

`func (o *FileSystemSnapshotPatch) GetPolicy() FixedLocationReference`

GetPolicy returns the Policy field if non-nil, zero value otherwise.

### GetPolicyOk

`func (o *FileSystemSnapshotPatch) GetPolicyOk() (*FixedLocationReference, bool)`

GetPolicyOk returns a tuple with the Policy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicy

`func (o *FileSystemSnapshotPatch) SetPolicy(v FixedLocationReference)`

SetPolicy sets Policy field to given value.

### HasPolicy

`func (o *FileSystemSnapshotPatch) HasPolicy() bool`

HasPolicy returns a boolean if a field has been set.

### GetSource

`func (o *FileSystemSnapshotPatch) GetSource() FixedLocationReference`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *FileSystemSnapshotPatch) GetSourceOk() (*FixedLocationReference, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *FileSystemSnapshotPatch) SetSource(v FixedLocationReference)`

SetSource sets Source field to given value.

### HasSource

`func (o *FileSystemSnapshotPatch) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetSuffix

`func (o *FileSystemSnapshotPatch) GetSuffix() string`

GetSuffix returns the Suffix field if non-nil, zero value otherwise.

### GetSuffixOk

`func (o *FileSystemSnapshotPatch) GetSuffixOk() (*string, bool)`

GetSuffixOk returns a tuple with the Suffix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuffix

`func (o *FileSystemSnapshotPatch) SetSuffix(v string)`

SetSuffix sets Suffix field to given value.

### HasSuffix

`func (o *FileSystemSnapshotPatch) HasSuffix() bool`

HasSuffix returns a boolean if a field has been set.

### GetTimeRemaining

`func (o *FileSystemSnapshotPatch) GetTimeRemaining() int64`

GetTimeRemaining returns the TimeRemaining field if non-nil, zero value otherwise.

### GetTimeRemainingOk

`func (o *FileSystemSnapshotPatch) GetTimeRemainingOk() (*int64, bool)`

GetTimeRemainingOk returns a tuple with the TimeRemaining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeRemaining

`func (o *FileSystemSnapshotPatch) SetTimeRemaining(v int64)`

SetTimeRemaining sets TimeRemaining field to given value.

### HasTimeRemaining

`func (o *FileSystemSnapshotPatch) HasTimeRemaining() bool`

HasTimeRemaining returns a boolean if a field has been set.

### GetKeepFor

`func (o *FileSystemSnapshotPatch) GetKeepFor() int64`

GetKeepFor returns the KeepFor field if non-nil, zero value otherwise.

### GetKeepForOk

`func (o *FileSystemSnapshotPatch) GetKeepForOk() (*int64, bool)`

GetKeepForOk returns a tuple with the KeepFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepFor

`func (o *FileSystemSnapshotPatch) SetKeepFor(v int64)`

SetKeepFor sets KeepFor field to given value.

### HasKeepFor

`func (o *FileSystemSnapshotPatch) HasKeepFor() bool`

HasKeepFor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


