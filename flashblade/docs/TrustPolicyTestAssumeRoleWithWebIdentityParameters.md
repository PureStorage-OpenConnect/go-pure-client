# TrustPolicyTestAssumeRoleWithWebIdentityParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RoleSessionName** | Pointer to **string** | The requested session name for the temporary credentials. | [optional] 
**SessionDuration** | Pointer to **int64** | The requested duration, in seconds, of the temporary credentials session. | [optional] 
**WebIdentityToken** | Pointer to **string** | The OIDC token (JWT) issued by the identity provider. | [optional] 

## Methods

### NewTrustPolicyTestAssumeRoleWithWebIdentityParameters

`func NewTrustPolicyTestAssumeRoleWithWebIdentityParameters() *TrustPolicyTestAssumeRoleWithWebIdentityParameters`

NewTrustPolicyTestAssumeRoleWithWebIdentityParameters instantiates a new TrustPolicyTestAssumeRoleWithWebIdentityParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrustPolicyTestAssumeRoleWithWebIdentityParametersWithDefaults

`func NewTrustPolicyTestAssumeRoleWithWebIdentityParametersWithDefaults() *TrustPolicyTestAssumeRoleWithWebIdentityParameters`

NewTrustPolicyTestAssumeRoleWithWebIdentityParametersWithDefaults instantiates a new TrustPolicyTestAssumeRoleWithWebIdentityParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRoleSessionName

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) GetRoleSessionName() string`

GetRoleSessionName returns the RoleSessionName field if non-nil, zero value otherwise.

### GetRoleSessionNameOk

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) GetRoleSessionNameOk() (*string, bool)`

GetRoleSessionNameOk returns a tuple with the RoleSessionName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleSessionName

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) SetRoleSessionName(v string)`

SetRoleSessionName sets RoleSessionName field to given value.

### HasRoleSessionName

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) HasRoleSessionName() bool`

HasRoleSessionName returns a boolean if a field has been set.

### GetSessionDuration

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) GetSessionDuration() int64`

GetSessionDuration returns the SessionDuration field if non-nil, zero value otherwise.

### GetSessionDurationOk

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) GetSessionDurationOk() (*int64, bool)`

GetSessionDurationOk returns a tuple with the SessionDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionDuration

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) SetSessionDuration(v int64)`

SetSessionDuration sets SessionDuration field to given value.

### HasSessionDuration

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) HasSessionDuration() bool`

HasSessionDuration returns a boolean if a field has been set.

### GetWebIdentityToken

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) GetWebIdentityToken() string`

GetWebIdentityToken returns the WebIdentityToken field if non-nil, zero value otherwise.

### GetWebIdentityTokenOk

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) GetWebIdentityTokenOk() (*string, bool)`

GetWebIdentityTokenOk returns a tuple with the WebIdentityToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebIdentityToken

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) SetWebIdentityToken(v string)`

SetWebIdentityToken sets WebIdentityToken field to given value.

### HasWebIdentityToken

`func (o *TrustPolicyTestAssumeRoleWithWebIdentityParameters) HasWebIdentityToken() bool`

HasWebIdentityToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


