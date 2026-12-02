# OidcSsoTestParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IdToken** | Pointer to **string** | An OIDC ID token issued by the identity provider, used to test its validity for object identity federation (STS).  | [optional] 

## Methods

### NewOidcSsoTestParameters

`func NewOidcSsoTestParameters() *OidcSsoTestParameters`

NewOidcSsoTestParameters instantiates a new OidcSsoTestParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOidcSsoTestParametersWithDefaults

`func NewOidcSsoTestParametersWithDefaults() *OidcSsoTestParameters`

NewOidcSsoTestParametersWithDefaults instantiates a new OidcSsoTestParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIdToken

`func (o *OidcSsoTestParameters) GetIdToken() string`

GetIdToken returns the IdToken field if non-nil, zero value otherwise.

### GetIdTokenOk

`func (o *OidcSsoTestParameters) GetIdTokenOk() (*string, bool)`

GetIdTokenOk returns a tuple with the IdToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdToken

`func (o *OidcSsoTestParameters) SetIdToken(v string)`

SetIdToken sets IdToken field to given value.

### HasIdToken

`func (o *OidcSsoTestParameters) HasIdToken() bool`

HasIdToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


