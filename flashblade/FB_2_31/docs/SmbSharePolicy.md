# SmbSharePolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to [**FixedReference**](FixedReference.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**ExclusiveMember** | Pointer to [**Reference**](Reference.md) | Reference to the resource the exclusive policy is created for. For reusable policies this field will be null. | [optional] 
**Id** | Pointer to **string** | A globally unique, system-generated ID. The ID cannot be modified and cannot refer to another resource.  | [optional] [readonly] 
**Name** | Pointer to **string** | A user-specified name. The name must be locally unique and can be changed.  | [optional] 
**Realms** | Pointer to [**[]FixedReference**](FixedReference.md) | Reference to the realms this resource belongs to. The value is set to empty array when the resource lives outside of a realm.  | [optional] [readonly] 
**Enabled** | Pointer to **bool** | If &#x60;true&#x60;, the policy is enabled. If not specified, defaults to &#x60;true&#x60;.  | [optional] 
**IsLocal** | Pointer to **bool** | Whether the policy is defined on the local array. | [optional] [readonly] 
**Location** | Pointer to [**FixedReference**](FixedReference.md) | Reference to the array where the policy is defined. | [optional] 
**PolicyType** | Pointer to **string** | Type of the policy. Valid values include &#x60;alert&#x60;, &#x60;audit&#x60;, &#x60;bucket-access&#x60;, &#x60;cross-origin-resource-sharing&#x60;, &#x60;network-access&#x60;, &#x60;nfs&#x60;, &#x60;object-access&#x60;, &#x60;s3-export&#x60;, &#x60;smb-client&#x60;, &#x60;smb-share&#x60;, &#x60;ssh-certificate-authority&#x60;, and &#x60;telemetry-metrics&#x60;.  | [optional] [readonly] 
**Rules** | Pointer to [**[]SmbSharePolicyRule**](SmbSharePolicyRule.md) | All of the rules that are part of this policy.  | [optional] 
**Workload** | Pointer to [**WorkloadConfigurationFixedReference**](WorkloadConfigurationFixedReference.md) | A reference to the workload that is managing this policy. Set the &#x60;id&#x60; or &#x60;name&#x60; of the workload to an empty string to remove the policy from the workload. The &#x60;name&#x60; and &#x60;configuration&#x60; may show as the string \&quot;(unknown)\&quot; briefly after a failover.  | [optional] 

## Methods

### NewSmbSharePolicy

`func NewSmbSharePolicy() *SmbSharePolicy`

NewSmbSharePolicy instantiates a new SmbSharePolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSmbSharePolicyWithDefaults

`func NewSmbSharePolicyWithDefaults() *SmbSharePolicy`

NewSmbSharePolicyWithDefaults instantiates a new SmbSharePolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *SmbSharePolicy) GetContext() FixedReference`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *SmbSharePolicy) GetContextOk() (*FixedReference, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *SmbSharePolicy) SetContext(v FixedReference)`

SetContext sets Context field to given value.

### HasContext

`func (o *SmbSharePolicy) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetExclusiveMember

`func (o *SmbSharePolicy) GetExclusiveMember() Reference`

GetExclusiveMember returns the ExclusiveMember field if non-nil, zero value otherwise.

### GetExclusiveMemberOk

`func (o *SmbSharePolicy) GetExclusiveMemberOk() (*Reference, bool)`

GetExclusiveMemberOk returns a tuple with the ExclusiveMember field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExclusiveMember

`func (o *SmbSharePolicy) SetExclusiveMember(v Reference)`

SetExclusiveMember sets ExclusiveMember field to given value.

### HasExclusiveMember

`func (o *SmbSharePolicy) HasExclusiveMember() bool`

HasExclusiveMember returns a boolean if a field has been set.

### GetId

`func (o *SmbSharePolicy) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SmbSharePolicy) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SmbSharePolicy) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *SmbSharePolicy) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *SmbSharePolicy) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SmbSharePolicy) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SmbSharePolicy) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *SmbSharePolicy) HasName() bool`

HasName returns a boolean if a field has been set.

### GetRealms

`func (o *SmbSharePolicy) GetRealms() []FixedReference`

GetRealms returns the Realms field if non-nil, zero value otherwise.

### GetRealmsOk

`func (o *SmbSharePolicy) GetRealmsOk() (*[]FixedReference, bool)`

GetRealmsOk returns a tuple with the Realms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRealms

`func (o *SmbSharePolicy) SetRealms(v []FixedReference)`

SetRealms sets Realms field to given value.

### HasRealms

`func (o *SmbSharePolicy) HasRealms() bool`

HasRealms returns a boolean if a field has been set.

### GetEnabled

`func (o *SmbSharePolicy) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *SmbSharePolicy) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *SmbSharePolicy) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *SmbSharePolicy) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetIsLocal

`func (o *SmbSharePolicy) GetIsLocal() bool`

GetIsLocal returns the IsLocal field if non-nil, zero value otherwise.

### GetIsLocalOk

`func (o *SmbSharePolicy) GetIsLocalOk() (*bool, bool)`

GetIsLocalOk returns a tuple with the IsLocal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsLocal

`func (o *SmbSharePolicy) SetIsLocal(v bool)`

SetIsLocal sets IsLocal field to given value.

### HasIsLocal

`func (o *SmbSharePolicy) HasIsLocal() bool`

HasIsLocal returns a boolean if a field has been set.

### GetLocation

`func (o *SmbSharePolicy) GetLocation() FixedReference`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *SmbSharePolicy) GetLocationOk() (*FixedReference, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *SmbSharePolicy) SetLocation(v FixedReference)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *SmbSharePolicy) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### GetPolicyType

`func (o *SmbSharePolicy) GetPolicyType() string`

GetPolicyType returns the PolicyType field if non-nil, zero value otherwise.

### GetPolicyTypeOk

`func (o *SmbSharePolicy) GetPolicyTypeOk() (*string, bool)`

GetPolicyTypeOk returns a tuple with the PolicyType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyType

`func (o *SmbSharePolicy) SetPolicyType(v string)`

SetPolicyType sets PolicyType field to given value.

### HasPolicyType

`func (o *SmbSharePolicy) HasPolicyType() bool`

HasPolicyType returns a boolean if a field has been set.

### GetRules

`func (o *SmbSharePolicy) GetRules() []SmbSharePolicyRule`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *SmbSharePolicy) GetRulesOk() (*[]SmbSharePolicyRule, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *SmbSharePolicy) SetRules(v []SmbSharePolicyRule)`

SetRules sets Rules field to given value.

### HasRules

`func (o *SmbSharePolicy) HasRules() bool`

HasRules returns a boolean if a field has been set.

### GetWorkload

`func (o *SmbSharePolicy) GetWorkload() WorkloadConfigurationFixedReference`

GetWorkload returns the Workload field if non-nil, zero value otherwise.

### GetWorkloadOk

`func (o *SmbSharePolicy) GetWorkloadOk() (*WorkloadConfigurationFixedReference, bool)`

GetWorkloadOk returns a tuple with the Workload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkload

`func (o *SmbSharePolicy) SetWorkload(v WorkloadConfigurationFixedReference)`

SetWorkload sets Workload field to given value.

### HasWorkload

`func (o *SmbSharePolicy) HasWorkload() bool`

HasWorkload returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


