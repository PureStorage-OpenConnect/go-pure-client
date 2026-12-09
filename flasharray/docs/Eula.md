# Eula

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReferenceWithType**](FixedReferenceWithType.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Agreement** | Pointer to **string** | The End User License Agreement text. | [optional] [readonly] 
**Signature** | Pointer to [**EulaSignature**](EulaSignature.md) |  | [optional] 

## Methods

### NewEula

`func NewEula() *Eula`

NewEula instantiates a new Eula object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEulaWithDefaults

`func NewEulaWithDefaults() *Eula`

NewEulaWithDefaults instantiates a new Eula object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *Eula) GetContext() FixedReferenceWithType`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *Eula) GetContextOk() (*FixedReferenceWithType, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *Eula) SetContext(v FixedReferenceWithType)`

SetContext sets Context field to given value.

### HasContext

`func (o *Eula) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetAgreement

`func (o *Eula) GetAgreement() string`

GetAgreement returns the Agreement field if non-nil, zero value otherwise.

### GetAgreementOk

`func (o *Eula) GetAgreementOk() (*string, bool)`

GetAgreementOk returns a tuple with the Agreement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgreement

`func (o *Eula) SetAgreement(v string)`

SetAgreement sets Agreement field to given value.

### HasAgreement

`func (o *Eula) HasAgreement() bool`

HasAgreement returns a boolean if a field has been set.

### GetSignature

`func (o *Eula) GetSignature() EulaSignature`

GetSignature returns the Signature field if non-nil, zero value otherwise.

### GetSignatureOk

`func (o *Eula) GetSignatureOk() (*EulaSignature, bool)`

GetSignatureOk returns a tuple with the Signature field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignature

`func (o *Eula) SetSignature(v EulaSignature)`

SetSignature sets Signature field to given value.

### HasSignature

`func (o *Eula) HasSignature() bool`

HasSignature returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


