# ObjectStoreTrustPolicyTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssumeRoleWithSamlParameters** | Pointer to [**TrustPolicyTestAssumeRoleWithSamlParameters**](TrustPolicyTestAssumeRoleWithSamlParameters.md) |  | [optional] 
**AssumeRoleWithWebIdentityParameters** | Pointer to [**TrustPolicyTestAssumeRoleWithWebIdentityParameters**](TrustPolicyTestAssumeRoleWithWebIdentityParameters.md) |  | [optional] 
**PolicyDocument** | Pointer to **string** | Trust policy document in the AWS IAM format. | [optional] 
**SimulatedRequestContext** | Pointer to [**TrustPolicyTestSimulatedRequestContext**](TrustPolicyTestSimulatedRequestContext.md) |  | [optional] 

## Methods

### NewObjectStoreTrustPolicyTest

`func NewObjectStoreTrustPolicyTest() *ObjectStoreTrustPolicyTest`

NewObjectStoreTrustPolicyTest instantiates a new ObjectStoreTrustPolicyTest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewObjectStoreTrustPolicyTestWithDefaults

`func NewObjectStoreTrustPolicyTestWithDefaults() *ObjectStoreTrustPolicyTest`

NewObjectStoreTrustPolicyTestWithDefaults instantiates a new ObjectStoreTrustPolicyTest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssumeRoleWithSamlParameters

`func (o *ObjectStoreTrustPolicyTest) GetAssumeRoleWithSamlParameters() TrustPolicyTestAssumeRoleWithSamlParameters`

GetAssumeRoleWithSamlParameters returns the AssumeRoleWithSamlParameters field if non-nil, zero value otherwise.

### GetAssumeRoleWithSamlParametersOk

`func (o *ObjectStoreTrustPolicyTest) GetAssumeRoleWithSamlParametersOk() (*TrustPolicyTestAssumeRoleWithSamlParameters, bool)`

GetAssumeRoleWithSamlParametersOk returns a tuple with the AssumeRoleWithSamlParameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssumeRoleWithSamlParameters

`func (o *ObjectStoreTrustPolicyTest) SetAssumeRoleWithSamlParameters(v TrustPolicyTestAssumeRoleWithSamlParameters)`

SetAssumeRoleWithSamlParameters sets AssumeRoleWithSamlParameters field to given value.

### HasAssumeRoleWithSamlParameters

`func (o *ObjectStoreTrustPolicyTest) HasAssumeRoleWithSamlParameters() bool`

HasAssumeRoleWithSamlParameters returns a boolean if a field has been set.

### GetAssumeRoleWithWebIdentityParameters

`func (o *ObjectStoreTrustPolicyTest) GetAssumeRoleWithWebIdentityParameters() TrustPolicyTestAssumeRoleWithWebIdentityParameters`

GetAssumeRoleWithWebIdentityParameters returns the AssumeRoleWithWebIdentityParameters field if non-nil, zero value otherwise.

### GetAssumeRoleWithWebIdentityParametersOk

`func (o *ObjectStoreTrustPolicyTest) GetAssumeRoleWithWebIdentityParametersOk() (*TrustPolicyTestAssumeRoleWithWebIdentityParameters, bool)`

GetAssumeRoleWithWebIdentityParametersOk returns a tuple with the AssumeRoleWithWebIdentityParameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssumeRoleWithWebIdentityParameters

`func (o *ObjectStoreTrustPolicyTest) SetAssumeRoleWithWebIdentityParameters(v TrustPolicyTestAssumeRoleWithWebIdentityParameters)`

SetAssumeRoleWithWebIdentityParameters sets AssumeRoleWithWebIdentityParameters field to given value.

### HasAssumeRoleWithWebIdentityParameters

`func (o *ObjectStoreTrustPolicyTest) HasAssumeRoleWithWebIdentityParameters() bool`

HasAssumeRoleWithWebIdentityParameters returns a boolean if a field has been set.

### GetPolicyDocument

`func (o *ObjectStoreTrustPolicyTest) GetPolicyDocument() string`

GetPolicyDocument returns the PolicyDocument field if non-nil, zero value otherwise.

### GetPolicyDocumentOk

`func (o *ObjectStoreTrustPolicyTest) GetPolicyDocumentOk() (*string, bool)`

GetPolicyDocumentOk returns a tuple with the PolicyDocument field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyDocument

`func (o *ObjectStoreTrustPolicyTest) SetPolicyDocument(v string)`

SetPolicyDocument sets PolicyDocument field to given value.

### HasPolicyDocument

`func (o *ObjectStoreTrustPolicyTest) HasPolicyDocument() bool`

HasPolicyDocument returns a boolean if a field has been set.

### GetSimulatedRequestContext

`func (o *ObjectStoreTrustPolicyTest) GetSimulatedRequestContext() TrustPolicyTestSimulatedRequestContext`

GetSimulatedRequestContext returns the SimulatedRequestContext field if non-nil, zero value otherwise.

### GetSimulatedRequestContextOk

`func (o *ObjectStoreTrustPolicyTest) GetSimulatedRequestContextOk() (*TrustPolicyTestSimulatedRequestContext, bool)`

GetSimulatedRequestContextOk returns a tuple with the SimulatedRequestContext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSimulatedRequestContext

`func (o *ObjectStoreTrustPolicyTest) SetSimulatedRequestContext(v TrustPolicyTestSimulatedRequestContext)`

SetSimulatedRequestContext sets SimulatedRequestContext field to given value.

### HasSimulatedRequestContext

`func (o *ObjectStoreTrustPolicyTest) HasSimulatedRequestContext() bool`

HasSimulatedRequestContext returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


