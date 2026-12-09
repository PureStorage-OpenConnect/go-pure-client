# PerformanceAntivirus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AntivirusPolicyEvaluationUsecPerReadOp** | Pointer to **int64** | The average time it takes to evaluate the antivirus policy for an I/O read request, measured in microseconds.  | [optional] [readonly] 
**AntivirusQueueUsecPerReadOp** | Pointer to **int64** | The average time an I/O read request waits in the antivirus scan queue, measured in microseconds.  | [optional] [readonly] 
**AntivirusScanUsecPerReadOp** | Pointer to **int64** | The average time it takes the array to scan a file for viruses during an I/O read request, measured in microseconds.  | [optional] [readonly] 
**AntivirusUsecPerReadOp** | Pointer to **int64** | The average time it takes to complete antivirus processing for an I/O read request, measured in microseconds. This is the total antivirus read-path latency, which includes policy evaluation, scan queuing, and scanning.  | [optional] [readonly] 

## Methods

### NewPerformanceAntivirus

`func NewPerformanceAntivirus() *PerformanceAntivirus`

NewPerformanceAntivirus instantiates a new PerformanceAntivirus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPerformanceAntivirusWithDefaults

`func NewPerformanceAntivirusWithDefaults() *PerformanceAntivirus`

NewPerformanceAntivirusWithDefaults instantiates a new PerformanceAntivirus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAntivirusPolicyEvaluationUsecPerReadOp

`func (o *PerformanceAntivirus) GetAntivirusPolicyEvaluationUsecPerReadOp() int64`

GetAntivirusPolicyEvaluationUsecPerReadOp returns the AntivirusPolicyEvaluationUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusPolicyEvaluationUsecPerReadOpOk

`func (o *PerformanceAntivirus) GetAntivirusPolicyEvaluationUsecPerReadOpOk() (*int64, bool)`

GetAntivirusPolicyEvaluationUsecPerReadOpOk returns a tuple with the AntivirusPolicyEvaluationUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusPolicyEvaluationUsecPerReadOp

`func (o *PerformanceAntivirus) SetAntivirusPolicyEvaluationUsecPerReadOp(v int64)`

SetAntivirusPolicyEvaluationUsecPerReadOp sets AntivirusPolicyEvaluationUsecPerReadOp field to given value.

### HasAntivirusPolicyEvaluationUsecPerReadOp

`func (o *PerformanceAntivirus) HasAntivirusPolicyEvaluationUsecPerReadOp() bool`

HasAntivirusPolicyEvaluationUsecPerReadOp returns a boolean if a field has been set.

### GetAntivirusQueueUsecPerReadOp

`func (o *PerformanceAntivirus) GetAntivirusQueueUsecPerReadOp() int64`

GetAntivirusQueueUsecPerReadOp returns the AntivirusQueueUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusQueueUsecPerReadOpOk

`func (o *PerformanceAntivirus) GetAntivirusQueueUsecPerReadOpOk() (*int64, bool)`

GetAntivirusQueueUsecPerReadOpOk returns a tuple with the AntivirusQueueUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusQueueUsecPerReadOp

`func (o *PerformanceAntivirus) SetAntivirusQueueUsecPerReadOp(v int64)`

SetAntivirusQueueUsecPerReadOp sets AntivirusQueueUsecPerReadOp field to given value.

### HasAntivirusQueueUsecPerReadOp

`func (o *PerformanceAntivirus) HasAntivirusQueueUsecPerReadOp() bool`

HasAntivirusQueueUsecPerReadOp returns a boolean if a field has been set.

### GetAntivirusScanUsecPerReadOp

`func (o *PerformanceAntivirus) GetAntivirusScanUsecPerReadOp() int64`

GetAntivirusScanUsecPerReadOp returns the AntivirusScanUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusScanUsecPerReadOpOk

`func (o *PerformanceAntivirus) GetAntivirusScanUsecPerReadOpOk() (*int64, bool)`

GetAntivirusScanUsecPerReadOpOk returns a tuple with the AntivirusScanUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusScanUsecPerReadOp

`func (o *PerformanceAntivirus) SetAntivirusScanUsecPerReadOp(v int64)`

SetAntivirusScanUsecPerReadOp sets AntivirusScanUsecPerReadOp field to given value.

### HasAntivirusScanUsecPerReadOp

`func (o *PerformanceAntivirus) HasAntivirusScanUsecPerReadOp() bool`

HasAntivirusScanUsecPerReadOp returns a boolean if a field has been set.

### GetAntivirusUsecPerReadOp

`func (o *PerformanceAntivirus) GetAntivirusUsecPerReadOp() int64`

GetAntivirusUsecPerReadOp returns the AntivirusUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusUsecPerReadOpOk

`func (o *PerformanceAntivirus) GetAntivirusUsecPerReadOpOk() (*int64, bool)`

GetAntivirusUsecPerReadOpOk returns a tuple with the AntivirusUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusUsecPerReadOp

`func (o *PerformanceAntivirus) SetAntivirusUsecPerReadOp(v int64)`

SetAntivirusUsecPerReadOp sets AntivirusUsecPerReadOp field to given value.

### HasAntivirusUsecPerReadOp

`func (o *PerformanceAntivirus) HasAntivirusUsecPerReadOp() bool`

HasAntivirusUsecPerReadOp returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


