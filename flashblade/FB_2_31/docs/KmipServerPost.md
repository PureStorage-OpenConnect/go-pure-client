# KmipServerPost

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CaCertificate** | Pointer to [**Reference**](Reference.md) | CA certificate used to validate the authenticity of the configured servers.  | [optional] 
**CaCertificateGroup** | Pointer to [**Reference**](Reference.md) | A certificate group containing CA certificates that can be used to validate the authenticity of the configured servers.  | [optional] 
**Uris** | Pointer to **[]string** | List of URIs for the configured KMIP servers in the format [protocol://]hostname:port. | [optional] 

## Methods

### NewKmipServerPost

`func NewKmipServerPost() *KmipServerPost`

NewKmipServerPost instantiates a new KmipServerPost object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKmipServerPostWithDefaults

`func NewKmipServerPostWithDefaults() *KmipServerPost`

NewKmipServerPostWithDefaults instantiates a new KmipServerPost object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCaCertificate

`func (o *KmipServerPost) GetCaCertificate() Reference`

GetCaCertificate returns the CaCertificate field if non-nil, zero value otherwise.

### GetCaCertificateOk

`func (o *KmipServerPost) GetCaCertificateOk() (*Reference, bool)`

GetCaCertificateOk returns a tuple with the CaCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaCertificate

`func (o *KmipServerPost) SetCaCertificate(v Reference)`

SetCaCertificate sets CaCertificate field to given value.

### HasCaCertificate

`func (o *KmipServerPost) HasCaCertificate() bool`

HasCaCertificate returns a boolean if a field has been set.

### GetCaCertificateGroup

`func (o *KmipServerPost) GetCaCertificateGroup() Reference`

GetCaCertificateGroup returns the CaCertificateGroup field if non-nil, zero value otherwise.

### GetCaCertificateGroupOk

`func (o *KmipServerPost) GetCaCertificateGroupOk() (*Reference, bool)`

GetCaCertificateGroupOk returns a tuple with the CaCertificateGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaCertificateGroup

`func (o *KmipServerPost) SetCaCertificateGroup(v Reference)`

SetCaCertificateGroup sets CaCertificateGroup field to given value.

### HasCaCertificateGroup

`func (o *KmipServerPost) HasCaCertificateGroup() bool`

HasCaCertificateGroup returns a boolean if a field has been set.

### GetUris

`func (o *KmipServerPost) GetUris() []string`

GetUris returns the Uris field if non-nil, zero value otherwise.

### GetUrisOk

`func (o *KmipServerPost) GetUrisOk() (*[]string, bool)`

GetUrisOk returns a tuple with the Uris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUris

`func (o *KmipServerPost) SetUris(v []string)`

SetUris sets Uris field to given value.

### HasUris

`func (o *KmipServerPost) HasUris() bool`

HasUris returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


