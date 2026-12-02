# TrustPolicyTestAssumeRoleWithSamlParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IdentityProvider** | Pointer to **string** | The identity provider referenced by the SAML assertion. | [optional] 
**SamlAssertion** | Pointer to **string** | The base64-encoded SAML assertion issued by the identity provider. | [optional] 
**SessionDuration** | Pointer to **int64** | The requested duration, in seconds, of the temporary credentials session. | [optional] 

## Methods

### NewTrustPolicyTestAssumeRoleWithSamlParameters

`func NewTrustPolicyTestAssumeRoleWithSamlParameters() *TrustPolicyTestAssumeRoleWithSamlParameters`

NewTrustPolicyTestAssumeRoleWithSamlParameters instantiates a new TrustPolicyTestAssumeRoleWithSamlParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrustPolicyTestAssumeRoleWithSamlParametersWithDefaults

`func NewTrustPolicyTestAssumeRoleWithSamlParametersWithDefaults() *TrustPolicyTestAssumeRoleWithSamlParameters`

NewTrustPolicyTestAssumeRoleWithSamlParametersWithDefaults instantiates a new TrustPolicyTestAssumeRoleWithSamlParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIdentityProvider

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) GetIdentityProvider() string`

GetIdentityProvider returns the IdentityProvider field if non-nil, zero value otherwise.

### GetIdentityProviderOk

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) GetIdentityProviderOk() (*string, bool)`

GetIdentityProviderOk returns a tuple with the IdentityProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityProvider

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) SetIdentityProvider(v string)`

SetIdentityProvider sets IdentityProvider field to given value.

### HasIdentityProvider

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) HasIdentityProvider() bool`

HasIdentityProvider returns a boolean if a field has been set.

### GetSamlAssertion

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) GetSamlAssertion() string`

GetSamlAssertion returns the SamlAssertion field if non-nil, zero value otherwise.

### GetSamlAssertionOk

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) GetSamlAssertionOk() (*string, bool)`

GetSamlAssertionOk returns a tuple with the SamlAssertion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSamlAssertion

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) SetSamlAssertion(v string)`

SetSamlAssertion sets SamlAssertion field to given value.

### HasSamlAssertion

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) HasSamlAssertion() bool`

HasSamlAssertion returns a boolean if a field has been set.

### GetSessionDuration

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) GetSessionDuration() int64`

GetSessionDuration returns the SessionDuration field if non-nil, zero value otherwise.

### GetSessionDurationOk

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) GetSessionDurationOk() (*int64, bool)`

GetSessionDurationOk returns a tuple with the SessionDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionDuration

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) SetSessionDuration(v int64)`

SetSessionDuration sets SessionDuration field to given value.

### HasSessionDuration

`func (o *TrustPolicyTestAssumeRoleWithSamlParameters) HasSessionDuration() bool`

HasSessionDuration returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


