# OidcSsoTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | If set to &#x60;true&#x60;, the OIDC SSO configuration is enabled. | [optional] 
**Idp** | Pointer to [**OidcSsoPostIdp**](OidcSsoPostIdp.md) |  | [optional] 
**Prn** | Pointer to **string** | Pure Resource Name of the identity provider | [optional] [readonly] 
**Services** | Pointer to **[]string** | Services that the OIDC SSO authentication is used for. Valid values: &#x60;object&#x60;.  | [optional] 
**Name** | Pointer to **string** | A new name for the provider | [optional] 
**TestParameters** | Pointer to [**[]OidcSsoTestParameters**](OidcSsoTestParameters.md) | A list of parameters for additional tests, one entry per identity provider ID token to test its validity for object identity federation (STS). Not persisted as part of the OIDC SSO configuration. If not specified, only the identity provider configuration itself is tested.  | [optional] 

## Methods

### NewOidcSsoTest

`func NewOidcSsoTest() *OidcSsoTest`

NewOidcSsoTest instantiates a new OidcSsoTest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOidcSsoTestWithDefaults

`func NewOidcSsoTestWithDefaults() *OidcSsoTest`

NewOidcSsoTestWithDefaults instantiates a new OidcSsoTest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *OidcSsoTest) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *OidcSsoTest) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *OidcSsoTest) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *OidcSsoTest) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetIdp

`func (o *OidcSsoTest) GetIdp() OidcSsoPostIdp`

GetIdp returns the Idp field if non-nil, zero value otherwise.

### GetIdpOk

`func (o *OidcSsoTest) GetIdpOk() (*OidcSsoPostIdp, bool)`

GetIdpOk returns a tuple with the Idp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdp

`func (o *OidcSsoTest) SetIdp(v OidcSsoPostIdp)`

SetIdp sets Idp field to given value.

### HasIdp

`func (o *OidcSsoTest) HasIdp() bool`

HasIdp returns a boolean if a field has been set.

### GetPrn

`func (o *OidcSsoTest) GetPrn() string`

GetPrn returns the Prn field if non-nil, zero value otherwise.

### GetPrnOk

`func (o *OidcSsoTest) GetPrnOk() (*string, bool)`

GetPrnOk returns a tuple with the Prn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrn

`func (o *OidcSsoTest) SetPrn(v string)`

SetPrn sets Prn field to given value.

### HasPrn

`func (o *OidcSsoTest) HasPrn() bool`

HasPrn returns a boolean if a field has been set.

### GetServices

`func (o *OidcSsoTest) GetServices() []string`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *OidcSsoTest) GetServicesOk() (*[]string, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *OidcSsoTest) SetServices(v []string)`

SetServices sets Services field to given value.

### HasServices

`func (o *OidcSsoTest) HasServices() bool`

HasServices returns a boolean if a field has been set.

### GetName

`func (o *OidcSsoTest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OidcSsoTest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OidcSsoTest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *OidcSsoTest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTestParameters

`func (o *OidcSsoTest) GetTestParameters() []OidcSsoTestParameters`

GetTestParameters returns the TestParameters field if non-nil, zero value otherwise.

### GetTestParametersOk

`func (o *OidcSsoTest) GetTestParametersOk() (*[]OidcSsoTestParameters, bool)`

GetTestParametersOk returns a tuple with the TestParameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTestParameters

`func (o *OidcSsoTest) SetTestParameters(v []OidcSsoTestParameters)`

SetTestParameters sets TestParameters field to given value.

### HasTestParameters

`func (o *OidcSsoTest) HasTestParameters() bool`

HasTestParameters returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


