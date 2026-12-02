# PolicyManagementAccessRoleBase

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Description** | Pointer to **string** | Optional description of the role. Maximum 256 characters.  | [optional] 
**PureDefined** | Pointer to **bool** | If &#x60;true&#x60;, then the role is system-created (Pure-defined), such as &#x60;admin&#x60;, &#x60;storage&#x60;, &#x60;support&#x60;, or &#x60;viewer&#x60;. If &#x60;false&#x60;, then the role is customer-defined.  | [optional] [readonly] 

## Methods

### NewPolicyManagementAccessRoleBase

`func NewPolicyManagementAccessRoleBase() *PolicyManagementAccessRoleBase`

NewPolicyManagementAccessRoleBase instantiates a new PolicyManagementAccessRoleBase object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPolicyManagementAccessRoleBaseWithDefaults

`func NewPolicyManagementAccessRoleBaseWithDefaults() *PolicyManagementAccessRoleBase`

NewPolicyManagementAccessRoleBaseWithDefaults instantiates a new PolicyManagementAccessRoleBase object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *PolicyManagementAccessRoleBase) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *PolicyManagementAccessRoleBase) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *PolicyManagementAccessRoleBase) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *PolicyManagementAccessRoleBase) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetDescription

`func (o *PolicyManagementAccessRoleBase) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PolicyManagementAccessRoleBase) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PolicyManagementAccessRoleBase) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PolicyManagementAccessRoleBase) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetPureDefined

`func (o *PolicyManagementAccessRoleBase) GetPureDefined() bool`

GetPureDefined returns the PureDefined field if non-nil, zero value otherwise.

### GetPureDefinedOk

`func (o *PolicyManagementAccessRoleBase) GetPureDefinedOk() (*bool, bool)`

GetPureDefinedOk returns a tuple with the PureDefined field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPureDefined

`func (o *PolicyManagementAccessRoleBase) SetPureDefined(v bool)`

SetPureDefined sets PureDefined field to given value.

### HasPureDefined

`func (o *PolicyManagementAccessRoleBase) HasPureDefined() bool`

HasPureDefined returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


