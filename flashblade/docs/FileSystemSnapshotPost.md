# FileSystemSnapshotPost

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**KeepFor** | Pointer to **int64** | The time to keep the snapshots for, in milliseconds. | [optional] 
**Suffix** | Pointer to **string** | The suffix of the snapshot, e.g., &#x60;snap1&#x60;. | [optional] 

## Methods

### NewFileSystemSnapshotPost

`func NewFileSystemSnapshotPost() *FileSystemSnapshotPost`

NewFileSystemSnapshotPost instantiates a new FileSystemSnapshotPost object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileSystemSnapshotPostWithDefaults

`func NewFileSystemSnapshotPostWithDefaults() *FileSystemSnapshotPost`

NewFileSystemSnapshotPostWithDefaults instantiates a new FileSystemSnapshotPost object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKeepFor

`func (o *FileSystemSnapshotPost) GetKeepFor() int64`

GetKeepFor returns the KeepFor field if non-nil, zero value otherwise.

### GetKeepForOk

`func (o *FileSystemSnapshotPost) GetKeepForOk() (*int64, bool)`

GetKeepForOk returns a tuple with the KeepFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepFor

`func (o *FileSystemSnapshotPost) SetKeepFor(v int64)`

SetKeepFor sets KeepFor field to given value.

### HasKeepFor

`func (o *FileSystemSnapshotPost) HasKeepFor() bool`

HasKeepFor returns a boolean if a field has been set.

### GetSuffix

`func (o *FileSystemSnapshotPost) GetSuffix() string`

GetSuffix returns the Suffix field if non-nil, zero value otherwise.

### GetSuffixOk

`func (o *FileSystemSnapshotPost) GetSuffixOk() (*string, bool)`

GetSuffixOk returns a tuple with the Suffix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuffix

`func (o *FileSystemSnapshotPost) SetSuffix(v string)`

SetSuffix sets Suffix field to given value.

### HasSuffix

`func (o *FileSystemSnapshotPost) HasSuffix() bool`

HasSuffix returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


