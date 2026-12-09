# NtpTestResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentAddress** | Pointer to **string** | Address of the component running the test. | [optional] 
**ComponentName** | Pointer to **string** | Name of the component running the test. | [optional] 
**Description** | Pointer to **string** | What the test is doing. | [optional] 
**Destination** | Pointer to **string** | The URI of the target server being tested. | [optional] 
**Enabled** | Pointer to **bool** | Whether the object being tested is enabled or not. Returns a value of &#x60;true&#x60; if the the service is enabled. Returns a value of &#x60;false&#x60; if the service is disabled.  | [optional] 
**ResultDetails** | Pointer to **string** | Additional information about the test result. | [optional] 
**Success** | Pointer to **bool** | Whether the object being tested passed the test or not. Returns a value of &#x60;true&#x60; if the specified test has succeeded. Returns a value of &#x60;false&#x60; if the specified test has failed.  | [optional] 
**TestType** | Pointer to **string** | Displays the type of test being performed. The returned values are determined by the &#x60;resource&#x60; being tested and its configuration. Values include &#x60;array-admin-group-searching&#x60;, &#x60;binding&#x60;, &#x60;connecting&#x60;, &#x60;phonehome&#x60;, &#x60;phonehome-ping&#x60;, &#x60;remote-assist&#x60;, &#x60;rootdse-searching&#x60;, &#x60;read-only-group-searching&#x60;, &#x60;storage-admin-group-searching&#x60;, and &#x60;validate-ntp-configuration&#x60;.  | [optional] 
**Context** | Pointer to [**FixedReferenceWithType**](FixedReferenceWithType.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 

## Methods

### NewNtpTestResult

`func NewNtpTestResult() *NtpTestResult`

NewNtpTestResult instantiates a new NtpTestResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNtpTestResultWithDefaults

`func NewNtpTestResultWithDefaults() *NtpTestResult`

NewNtpTestResultWithDefaults instantiates a new NtpTestResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentAddress

`func (o *NtpTestResult) GetComponentAddress() string`

GetComponentAddress returns the ComponentAddress field if non-nil, zero value otherwise.

### GetComponentAddressOk

`func (o *NtpTestResult) GetComponentAddressOk() (*string, bool)`

GetComponentAddressOk returns a tuple with the ComponentAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentAddress

`func (o *NtpTestResult) SetComponentAddress(v string)`

SetComponentAddress sets ComponentAddress field to given value.

### HasComponentAddress

`func (o *NtpTestResult) HasComponentAddress() bool`

HasComponentAddress returns a boolean if a field has been set.

### GetComponentName

`func (o *NtpTestResult) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *NtpTestResult) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *NtpTestResult) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.

### HasComponentName

`func (o *NtpTestResult) HasComponentName() bool`

HasComponentName returns a boolean if a field has been set.

### GetDescription

`func (o *NtpTestResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NtpTestResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NtpTestResult) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NtpTestResult) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetDestination

`func (o *NtpTestResult) GetDestination() string`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *NtpTestResult) GetDestinationOk() (*string, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *NtpTestResult) SetDestination(v string)`

SetDestination sets Destination field to given value.

### HasDestination

`func (o *NtpTestResult) HasDestination() bool`

HasDestination returns a boolean if a field has been set.

### GetEnabled

`func (o *NtpTestResult) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *NtpTestResult) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *NtpTestResult) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *NtpTestResult) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetResultDetails

`func (o *NtpTestResult) GetResultDetails() string`

GetResultDetails returns the ResultDetails field if non-nil, zero value otherwise.

### GetResultDetailsOk

`func (o *NtpTestResult) GetResultDetailsOk() (*string, bool)`

GetResultDetailsOk returns a tuple with the ResultDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResultDetails

`func (o *NtpTestResult) SetResultDetails(v string)`

SetResultDetails sets ResultDetails field to given value.

### HasResultDetails

`func (o *NtpTestResult) HasResultDetails() bool`

HasResultDetails returns a boolean if a field has been set.

### GetSuccess

`func (o *NtpTestResult) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *NtpTestResult) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *NtpTestResult) SetSuccess(v bool)`

SetSuccess sets Success field to given value.

### HasSuccess

`func (o *NtpTestResult) HasSuccess() bool`

HasSuccess returns a boolean if a field has been set.

### GetTestType

`func (o *NtpTestResult) GetTestType() string`

GetTestType returns the TestType field if non-nil, zero value otherwise.

### GetTestTypeOk

`func (o *NtpTestResult) GetTestTypeOk() (*string, bool)`

GetTestTypeOk returns a tuple with the TestType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTestType

`func (o *NtpTestResult) SetTestType(v string)`

SetTestType sets TestType field to given value.

### HasTestType

`func (o *NtpTestResult) HasTestType() bool`

HasTestType returns a boolean if a field has been set.

### GetContext

`func (o *NtpTestResult) GetContext() FixedReferenceWithType`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *NtpTestResult) GetContextOk() (*FixedReferenceWithType, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *NtpTestResult) SetContext(v FixedReferenceWithType)`

SetContext sets Context field to given value.

### HasContext

`func (o *NtpTestResult) HasContext() bool`

HasContext returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


