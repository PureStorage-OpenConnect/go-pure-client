# Saml2SsoTestParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SamlAssertion** | Pointer to **string** | A SAML assertion issued by the identity provider, used to test its validity for object identity federation (STS).  | [optional] 

## Methods

### NewSaml2SsoTestParameters

`func NewSaml2SsoTestParameters() *Saml2SsoTestParameters`

NewSaml2SsoTestParameters instantiates a new Saml2SsoTestParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSaml2SsoTestParametersWithDefaults

`func NewSaml2SsoTestParametersWithDefaults() *Saml2SsoTestParameters`

NewSaml2SsoTestParametersWithDefaults instantiates a new Saml2SsoTestParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSamlAssertion

`func (o *Saml2SsoTestParameters) GetSamlAssertion() string`

GetSamlAssertion returns the SamlAssertion field if non-nil, zero value otherwise.

### GetSamlAssertionOk

`func (o *Saml2SsoTestParameters) GetSamlAssertionOk() (*string, bool)`

GetSamlAssertionOk returns a tuple with the SamlAssertion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSamlAssertion

`func (o *Saml2SsoTestParameters) SetSamlAssertion(v string)`

SetSamlAssertion sets SamlAssertion field to given value.

### HasSamlAssertion

`func (o *Saml2SsoTestParameters) HasSamlAssertion() bool`

HasSamlAssertion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


