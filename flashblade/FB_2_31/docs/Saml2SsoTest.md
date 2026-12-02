# Saml2SsoTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | A globally unique, system-generated ID. The ID cannot be modified and cannot refer to another resource.  | [optional] [readonly] 
**Name** | Pointer to **string** | A user-specified name. The name must be locally unique and can be changed.  | [optional] 
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**ArrayUrl** | Pointer to **string** | The URL of the array. | [optional] 
**Binding** | Pointer to **string** | SAML2 binding to use for the request from Flashblade to the Identity Provider. Valid values: &#x60;http-redirect&#x60;, &#x60;none&#x60;. Defaults to &#x60;http-redirect&#x60;.  | [optional] 
**Enabled** | Pointer to **bool** | If set to &#x60;true&#x60;, the SAML2 SSO configuration is enabled. | [optional] 
**Idp** | Pointer to [**Saml2SsoIdp**](Saml2SsoIdp.md) |  | [optional] 
**Management** | Pointer to [**Saml2SsoManagement**](Saml2SsoManagement.md) |  | [optional] 
**Prn** | Pointer to **string** | Pure Resource Name of the identity provider | [optional] [readonly] 
**Services** | Pointer to **[]string** | Services that the SAML2 SSO authentication is used for. Valid values: &#x60;management&#x60;, &#x60;object&#x60;. Defaults to &#x60;management&#x60;.  | [optional] 
**Sp** | Pointer to [**Saml2SsoSp**](Saml2SsoSp.md) |  | [optional] 
**TestParameters** | Pointer to [**[]Saml2SsoTestParameters**](Saml2SsoTestParameters.md) | A list of parameters for additional tests, one entry per SAML assertion to test its validity for object identity federation (STS). Only applicable when &#x60;services&#x60; includes &#x60;object&#x60;; has no effect for the &#x60;management&#x60; service. Not persisted as part of the SAML2 SSO configuration. If not specified, only the identity provider configuration itself is tested.  | [optional] 

## Methods

### NewSaml2SsoTest

`func NewSaml2SsoTest() *Saml2SsoTest`

NewSaml2SsoTest instantiates a new Saml2SsoTest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSaml2SsoTestWithDefaults

`func NewSaml2SsoTestWithDefaults() *Saml2SsoTest`

NewSaml2SsoTestWithDefaults instantiates a new Saml2SsoTest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Saml2SsoTest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Saml2SsoTest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Saml2SsoTest) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *Saml2SsoTest) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *Saml2SsoTest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Saml2SsoTest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Saml2SsoTest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *Saml2SsoTest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetContext

`func (o *Saml2SsoTest) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *Saml2SsoTest) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *Saml2SsoTest) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *Saml2SsoTest) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetArrayUrl

`func (o *Saml2SsoTest) GetArrayUrl() string`

GetArrayUrl returns the ArrayUrl field if non-nil, zero value otherwise.

### GetArrayUrlOk

`func (o *Saml2SsoTest) GetArrayUrlOk() (*string, bool)`

GetArrayUrlOk returns a tuple with the ArrayUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArrayUrl

`func (o *Saml2SsoTest) SetArrayUrl(v string)`

SetArrayUrl sets ArrayUrl field to given value.

### HasArrayUrl

`func (o *Saml2SsoTest) HasArrayUrl() bool`

HasArrayUrl returns a boolean if a field has been set.

### GetBinding

`func (o *Saml2SsoTest) GetBinding() string`

GetBinding returns the Binding field if non-nil, zero value otherwise.

### GetBindingOk

`func (o *Saml2SsoTest) GetBindingOk() (*string, bool)`

GetBindingOk returns a tuple with the Binding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinding

`func (o *Saml2SsoTest) SetBinding(v string)`

SetBinding sets Binding field to given value.

### HasBinding

`func (o *Saml2SsoTest) HasBinding() bool`

HasBinding returns a boolean if a field has been set.

### GetEnabled

`func (o *Saml2SsoTest) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *Saml2SsoTest) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *Saml2SsoTest) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *Saml2SsoTest) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetIdp

`func (o *Saml2SsoTest) GetIdp() Saml2SsoIdp`

GetIdp returns the Idp field if non-nil, zero value otherwise.

### GetIdpOk

`func (o *Saml2SsoTest) GetIdpOk() (*Saml2SsoIdp, bool)`

GetIdpOk returns a tuple with the Idp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdp

`func (o *Saml2SsoTest) SetIdp(v Saml2SsoIdp)`

SetIdp sets Idp field to given value.

### HasIdp

`func (o *Saml2SsoTest) HasIdp() bool`

HasIdp returns a boolean if a field has been set.

### GetManagement

`func (o *Saml2SsoTest) GetManagement() Saml2SsoManagement`

GetManagement returns the Management field if non-nil, zero value otherwise.

### GetManagementOk

`func (o *Saml2SsoTest) GetManagementOk() (*Saml2SsoManagement, bool)`

GetManagementOk returns a tuple with the Management field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagement

`func (o *Saml2SsoTest) SetManagement(v Saml2SsoManagement)`

SetManagement sets Management field to given value.

### HasManagement

`func (o *Saml2SsoTest) HasManagement() bool`

HasManagement returns a boolean if a field has been set.

### GetPrn

`func (o *Saml2SsoTest) GetPrn() string`

GetPrn returns the Prn field if non-nil, zero value otherwise.

### GetPrnOk

`func (o *Saml2SsoTest) GetPrnOk() (*string, bool)`

GetPrnOk returns a tuple with the Prn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrn

`func (o *Saml2SsoTest) SetPrn(v string)`

SetPrn sets Prn field to given value.

### HasPrn

`func (o *Saml2SsoTest) HasPrn() bool`

HasPrn returns a boolean if a field has been set.

### GetServices

`func (o *Saml2SsoTest) GetServices() []string`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *Saml2SsoTest) GetServicesOk() (*[]string, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *Saml2SsoTest) SetServices(v []string)`

SetServices sets Services field to given value.

### HasServices

`func (o *Saml2SsoTest) HasServices() bool`

HasServices returns a boolean if a field has been set.

### GetSp

`func (o *Saml2SsoTest) GetSp() Saml2SsoSp`

GetSp returns the Sp field if non-nil, zero value otherwise.

### GetSpOk

`func (o *Saml2SsoTest) GetSpOk() (*Saml2SsoSp, bool)`

GetSpOk returns a tuple with the Sp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSp

`func (o *Saml2SsoTest) SetSp(v Saml2SsoSp)`

SetSp sets Sp field to given value.

### HasSp

`func (o *Saml2SsoTest) HasSp() bool`

HasSp returns a boolean if a field has been set.

### GetTestParameters

`func (o *Saml2SsoTest) GetTestParameters() []Saml2SsoTestParameters`

GetTestParameters returns the TestParameters field if non-nil, zero value otherwise.

### GetTestParametersOk

`func (o *Saml2SsoTest) GetTestParametersOk() (*[]Saml2SsoTestParameters, bool)`

GetTestParametersOk returns a tuple with the TestParameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTestParameters

`func (o *Saml2SsoTest) SetTestParameters(v []Saml2SsoTestParameters)`

SetTestParameters sets TestParameters field to given value.

### HasTestParameters

`func (o *Saml2SsoTest) HasTestParameters() bool`

HasTestParameters returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


