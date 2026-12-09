# PodPerformanceByArray

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BytesPerMirroredWrite** | Pointer to **int64** | The average I/O size per mirrored write, measured in bytes.  | [optional] [readonly] 
**BytesPerOp** | Pointer to **int64** | The average I/O size for both read and write (all) operations.  | [optional] [readonly] 
**BytesPerRead** | Pointer to **int64** | The average I/O size per read, measured in bytes.  | [optional] [readonly] 
**BytesPerWrite** | Pointer to **int64** | The average I/O size per write, measured in bytes.  | [optional] [readonly] 
**CachedReadBytesPerSec** | Pointer to **int64** | The number of cached bytes read, measured in bytes per second. | [optional] [readonly] 
**CachedReadsPerSec** | Pointer to **int64** | The number of cached read requests, measured in requests per second. | [optional] [readonly] 
**MirroredWriteBytesPerSec** | Pointer to **int64** | The number of mirrored bytes written per second.  | [optional] [readonly] 
**MirroredWritesPerSec** | Pointer to **int64** | The number of mirrored writes per second.  | [optional] [readonly] 
**NonCachedReadBytesPerSec** | Pointer to **int64** | The number of non-cached bytes read, measured in bytes per second. | [optional] [readonly] 
**NonCachedReadsPerSec** | Pointer to **int64** | The number of non-cached read requests, measured in requests per second. | [optional] [readonly] 
**QosRateLimitUsecPerMirroredWriteOp** | Pointer to **int64** | The average time it takes the array to process a mirrored I/O write request, measured in microseconds.  | [optional] [readonly] 
**QosRateLimitUsecPerReadOp** | Pointer to **int64** | The average time spent waiting due to QoS rate limiting for a read request, measured in microseconds.  | [optional] [readonly] 
**QosRateLimitUsecPerWriteOp** | Pointer to **int64** | The average time that a write I/O request spends waiting as a result of the volume reaching its QoS bandwidth limit, measured in microseconds.  | [optional] [readonly] 
**QosSchedulingUsecPerMirroredWriteOp** | Pointer to **int64** | The average time that a mirrored write I/O gets delayed due to QoS scheduling, measured in microseconds.  | [optional] [readonly] 
**QosSchedulingUsecPerReadOp** | Pointer to **int64** | The average time that a read I/O gets delayed due to QoS scheduling, measured in microseconds.  | [optional] [readonly] 
**QosSchedulingUsecPerWriteOp** | Pointer to **int64** | The average time that a write I/O gets delayed due to QoS scheduling, measured in microseconds.  | [optional] [readonly] 
**QueueUsecPerMirroredWriteOp** | Pointer to **int64** | The average time that a mirrored write I/O request spends in the kernel waiting to be served, measured in microseconds.  | [optional] [readonly] 
**QueueUsecPerReadOp** | Pointer to **int64** | The average time that a read I/O request spends in the kernel waiting to be served, measured in microseconds.  | [optional] [readonly] 
**QueueUsecPerWriteOp** | Pointer to **int64** | The average time that a write I/O request spends in the kernel waiting to be served, measured in microseconds.  | [optional] [readonly] 
**ReadBytesPerSec** | Pointer to **int64** | The number of bytes read per second.  | [optional] [readonly] 
**ReadCacheHitRatio** | Pointer to **float32** | The ratio of read requests served directly from the cache. | [optional] [readonly] 
**ReadsPerSec** | Pointer to **int64** | The number of read requests processed per second.  | [optional] [readonly] 
**SanUsecPerMirroredWriteOp** | Pointer to **int64** | The average time required to transfer data from the initiator to the array for a mirrored write request, measured in microseconds.  | [optional] [readonly] 
**SanUsecPerReadOp** | Pointer to **int64** | The average time required to transfer data from the array to the initiator for a read request, measured in microseconds.  | [optional] [readonly] 
**SanUsecPerWriteOp** | Pointer to **int64** | The average time required to transfer data from the initiator to the array for a write request, measured in microseconds.  | [optional] [readonly] 
**ServiceUsecPerMirroredWriteOp** | Pointer to **int64** | The average time required for the array to service a mirrored write request, measured in microseconds.  | [optional] [readonly] 
**ServiceUsecPerReadOp** | Pointer to **int64** | The average time required for the array to service a read request, measured in microseconds.  | [optional] [readonly] 
**ServiceUsecPerReadOpCacheReduction** | Pointer to **float32** | The percentage reduction in &#x60;service_usec_per_read_op&#x60; due to data cache hits. For example, a value of 0.25 indicates that the value of &#x60;service_usec_per_read_op&#x60; is 25&amp;#37; lower than it would have been without any data cache hits.  | [optional] 
**ServiceUsecPerReadOpCached** | Pointer to **int64** | The average time required for the array to service a read request that is satisfied by a cache hit, measured in microseconds.  | [optional] [readonly] 
**ServiceUsecPerReadOpNonCached** | Pointer to **int64** | The average time required for the array to service a read request that is not satisfied by a cache hit, measured in microseconds.  | [optional] [readonly] 
**ServiceUsecPerWriteOp** | Pointer to **int64** | The average time required for the array to service a write request, measured in microseconds.  | [optional] [readonly] 
**Time** | Pointer to **int64** | The time when the sample performance data was taken, measured in milliseconds since the UNIX epoch.  | [optional] [readonly] 
**UsecPerMirroredWriteOp** | Pointer to **int64** | The average time it takes the array to process a mirrored I/O write request, measured in microseconds. Beginning in Purity 6.3.14 and 6.4.10 and later, including later major versions (6.5.x, 6.6.x and beyond), queue time is included. The average time does not include SAN time or QoS rate limit time.  | [optional] [readonly] 
**UsecPerReadOp** | Pointer to **int64** | The average time it takes the array to process an I/O read request, measured in microseconds. Beginning in Purity 6.3.14 and 6.4.10 and later, including later major versions (6.5.x, 6.6.x and beyond), queue time is included. The average time does not include SAN time or QoS rate limit time.  | [optional] [readonly] 
**UsecPerWriteOp** | Pointer to **int64** | The average time it takes the array to process an I/O write request, measured in microseconds. Beginning in Purity 6.3.14 and 6.4.10 and later, including later major versions (6.5.x, 6.6.x and beyond), queue time is included. The average time does not include SAN time or QoS rate limit time.  | [optional] [readonly] 
**WriteBytesPerSec** | Pointer to **int64** | The number of bytes written per second. | [optional] [readonly] 
**WritesPerSec** | Pointer to **int64** | The number of write requests processed per second. | [optional] [readonly] 
**MirroredOthersPerSec** | Pointer to **int64** | The number of mirrored other requests processed per second. | [optional] [readonly] 
**OthersPerSec** | Pointer to **int64** | The number of other requests processed per second. | [optional] [readonly] 
**UsecPerMirroredOtherOp** | Pointer to **int64** | The average time it takes the array to process a mirrored I/O other request, measured in microseconds.  | [optional] [readonly] 
**UsecPerOtherOp** | Pointer to **int64** | The average time it takes the array to process an I/O other request, measured in microseconds.  | [optional] [readonly] 
**AntivirusPolicyEvaluationUsecPerReadOp** | Pointer to **int64** | The average time it takes to evaluate the antivirus policy for an I/O read request, measured in microseconds.  | [optional] [readonly] 
**AntivirusQueueUsecPerReadOp** | Pointer to **int64** | The average time an I/O read request waits in the antivirus scan queue, measured in microseconds.  | [optional] [readonly] 
**AntivirusScanUsecPerReadOp** | Pointer to **int64** | The average time it takes the array to scan a file for viruses during an I/O read request, measured in microseconds.  | [optional] [readonly] 
**AntivirusUsecPerReadOp** | Pointer to **int64** | The average time it takes to complete antivirus processing for an I/O read request, measured in microseconds. This is the total antivirus read-path latency, which includes policy evaluation, scan queuing, and scanning.  | [optional] [readonly] 
**Id** | Pointer to **string** | A globally unique, system-generated ID. The ID cannot be modified and cannot refer to another resource.  | [optional] [readonly] 
**Name** | Pointer to **string** | A user-specified name. The name must be locally unique and can be changed.  | [optional] 
**Context** | Pointer to [**FixedReferenceWithType**](FixedReferenceWithType.md) | The context in which the operation was performed.  Valid values include a reference to any array which is a member of the same fleet or to the fleet itself.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | [optional] [readonly] 
**Array** | Pointer to [**Resource**](Resource.md) | The array on which the performance metrics were recorded.  | [optional] 
**Member** | Pointer to [**FixedReferenceWithType**](FixedReferenceWithType.md) | The member that shares this pod.  | [optional] 

## Methods

### NewPodPerformanceByArray

`func NewPodPerformanceByArray() *PodPerformanceByArray`

NewPodPerformanceByArray instantiates a new PodPerformanceByArray object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPodPerformanceByArrayWithDefaults

`func NewPodPerformanceByArrayWithDefaults() *PodPerformanceByArray`

NewPodPerformanceByArrayWithDefaults instantiates a new PodPerformanceByArray object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBytesPerMirroredWrite

`func (o *PodPerformanceByArray) GetBytesPerMirroredWrite() int64`

GetBytesPerMirroredWrite returns the BytesPerMirroredWrite field if non-nil, zero value otherwise.

### GetBytesPerMirroredWriteOk

`func (o *PodPerformanceByArray) GetBytesPerMirroredWriteOk() (*int64, bool)`

GetBytesPerMirroredWriteOk returns a tuple with the BytesPerMirroredWrite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytesPerMirroredWrite

`func (o *PodPerformanceByArray) SetBytesPerMirroredWrite(v int64)`

SetBytesPerMirroredWrite sets BytesPerMirroredWrite field to given value.

### HasBytesPerMirroredWrite

`func (o *PodPerformanceByArray) HasBytesPerMirroredWrite() bool`

HasBytesPerMirroredWrite returns a boolean if a field has been set.

### GetBytesPerOp

`func (o *PodPerformanceByArray) GetBytesPerOp() int64`

GetBytesPerOp returns the BytesPerOp field if non-nil, zero value otherwise.

### GetBytesPerOpOk

`func (o *PodPerformanceByArray) GetBytesPerOpOk() (*int64, bool)`

GetBytesPerOpOk returns a tuple with the BytesPerOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytesPerOp

`func (o *PodPerformanceByArray) SetBytesPerOp(v int64)`

SetBytesPerOp sets BytesPerOp field to given value.

### HasBytesPerOp

`func (o *PodPerformanceByArray) HasBytesPerOp() bool`

HasBytesPerOp returns a boolean if a field has been set.

### GetBytesPerRead

`func (o *PodPerformanceByArray) GetBytesPerRead() int64`

GetBytesPerRead returns the BytesPerRead field if non-nil, zero value otherwise.

### GetBytesPerReadOk

`func (o *PodPerformanceByArray) GetBytesPerReadOk() (*int64, bool)`

GetBytesPerReadOk returns a tuple with the BytesPerRead field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytesPerRead

`func (o *PodPerformanceByArray) SetBytesPerRead(v int64)`

SetBytesPerRead sets BytesPerRead field to given value.

### HasBytesPerRead

`func (o *PodPerformanceByArray) HasBytesPerRead() bool`

HasBytesPerRead returns a boolean if a field has been set.

### GetBytesPerWrite

`func (o *PodPerformanceByArray) GetBytesPerWrite() int64`

GetBytesPerWrite returns the BytesPerWrite field if non-nil, zero value otherwise.

### GetBytesPerWriteOk

`func (o *PodPerformanceByArray) GetBytesPerWriteOk() (*int64, bool)`

GetBytesPerWriteOk returns a tuple with the BytesPerWrite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytesPerWrite

`func (o *PodPerformanceByArray) SetBytesPerWrite(v int64)`

SetBytesPerWrite sets BytesPerWrite field to given value.

### HasBytesPerWrite

`func (o *PodPerformanceByArray) HasBytesPerWrite() bool`

HasBytesPerWrite returns a boolean if a field has been set.

### GetCachedReadBytesPerSec

`func (o *PodPerformanceByArray) GetCachedReadBytesPerSec() int64`

GetCachedReadBytesPerSec returns the CachedReadBytesPerSec field if non-nil, zero value otherwise.

### GetCachedReadBytesPerSecOk

`func (o *PodPerformanceByArray) GetCachedReadBytesPerSecOk() (*int64, bool)`

GetCachedReadBytesPerSecOk returns a tuple with the CachedReadBytesPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedReadBytesPerSec

`func (o *PodPerformanceByArray) SetCachedReadBytesPerSec(v int64)`

SetCachedReadBytesPerSec sets CachedReadBytesPerSec field to given value.

### HasCachedReadBytesPerSec

`func (o *PodPerformanceByArray) HasCachedReadBytesPerSec() bool`

HasCachedReadBytesPerSec returns a boolean if a field has been set.

### GetCachedReadsPerSec

`func (o *PodPerformanceByArray) GetCachedReadsPerSec() int64`

GetCachedReadsPerSec returns the CachedReadsPerSec field if non-nil, zero value otherwise.

### GetCachedReadsPerSecOk

`func (o *PodPerformanceByArray) GetCachedReadsPerSecOk() (*int64, bool)`

GetCachedReadsPerSecOk returns a tuple with the CachedReadsPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCachedReadsPerSec

`func (o *PodPerformanceByArray) SetCachedReadsPerSec(v int64)`

SetCachedReadsPerSec sets CachedReadsPerSec field to given value.

### HasCachedReadsPerSec

`func (o *PodPerformanceByArray) HasCachedReadsPerSec() bool`

HasCachedReadsPerSec returns a boolean if a field has been set.

### GetMirroredWriteBytesPerSec

`func (o *PodPerformanceByArray) GetMirroredWriteBytesPerSec() int64`

GetMirroredWriteBytesPerSec returns the MirroredWriteBytesPerSec field if non-nil, zero value otherwise.

### GetMirroredWriteBytesPerSecOk

`func (o *PodPerformanceByArray) GetMirroredWriteBytesPerSecOk() (*int64, bool)`

GetMirroredWriteBytesPerSecOk returns a tuple with the MirroredWriteBytesPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMirroredWriteBytesPerSec

`func (o *PodPerformanceByArray) SetMirroredWriteBytesPerSec(v int64)`

SetMirroredWriteBytesPerSec sets MirroredWriteBytesPerSec field to given value.

### HasMirroredWriteBytesPerSec

`func (o *PodPerformanceByArray) HasMirroredWriteBytesPerSec() bool`

HasMirroredWriteBytesPerSec returns a boolean if a field has been set.

### GetMirroredWritesPerSec

`func (o *PodPerformanceByArray) GetMirroredWritesPerSec() int64`

GetMirroredWritesPerSec returns the MirroredWritesPerSec field if non-nil, zero value otherwise.

### GetMirroredWritesPerSecOk

`func (o *PodPerformanceByArray) GetMirroredWritesPerSecOk() (*int64, bool)`

GetMirroredWritesPerSecOk returns a tuple with the MirroredWritesPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMirroredWritesPerSec

`func (o *PodPerformanceByArray) SetMirroredWritesPerSec(v int64)`

SetMirroredWritesPerSec sets MirroredWritesPerSec field to given value.

### HasMirroredWritesPerSec

`func (o *PodPerformanceByArray) HasMirroredWritesPerSec() bool`

HasMirroredWritesPerSec returns a boolean if a field has been set.

### GetNonCachedReadBytesPerSec

`func (o *PodPerformanceByArray) GetNonCachedReadBytesPerSec() int64`

GetNonCachedReadBytesPerSec returns the NonCachedReadBytesPerSec field if non-nil, zero value otherwise.

### GetNonCachedReadBytesPerSecOk

`func (o *PodPerformanceByArray) GetNonCachedReadBytesPerSecOk() (*int64, bool)`

GetNonCachedReadBytesPerSecOk returns a tuple with the NonCachedReadBytesPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonCachedReadBytesPerSec

`func (o *PodPerformanceByArray) SetNonCachedReadBytesPerSec(v int64)`

SetNonCachedReadBytesPerSec sets NonCachedReadBytesPerSec field to given value.

### HasNonCachedReadBytesPerSec

`func (o *PodPerformanceByArray) HasNonCachedReadBytesPerSec() bool`

HasNonCachedReadBytesPerSec returns a boolean if a field has been set.

### GetNonCachedReadsPerSec

`func (o *PodPerformanceByArray) GetNonCachedReadsPerSec() int64`

GetNonCachedReadsPerSec returns the NonCachedReadsPerSec field if non-nil, zero value otherwise.

### GetNonCachedReadsPerSecOk

`func (o *PodPerformanceByArray) GetNonCachedReadsPerSecOk() (*int64, bool)`

GetNonCachedReadsPerSecOk returns a tuple with the NonCachedReadsPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonCachedReadsPerSec

`func (o *PodPerformanceByArray) SetNonCachedReadsPerSec(v int64)`

SetNonCachedReadsPerSec sets NonCachedReadsPerSec field to given value.

### HasNonCachedReadsPerSec

`func (o *PodPerformanceByArray) HasNonCachedReadsPerSec() bool`

HasNonCachedReadsPerSec returns a boolean if a field has been set.

### GetQosRateLimitUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) GetQosRateLimitUsecPerMirroredWriteOp() int64`

GetQosRateLimitUsecPerMirroredWriteOp returns the QosRateLimitUsecPerMirroredWriteOp field if non-nil, zero value otherwise.

### GetQosRateLimitUsecPerMirroredWriteOpOk

`func (o *PodPerformanceByArray) GetQosRateLimitUsecPerMirroredWriteOpOk() (*int64, bool)`

GetQosRateLimitUsecPerMirroredWriteOpOk returns a tuple with the QosRateLimitUsecPerMirroredWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQosRateLimitUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) SetQosRateLimitUsecPerMirroredWriteOp(v int64)`

SetQosRateLimitUsecPerMirroredWriteOp sets QosRateLimitUsecPerMirroredWriteOp field to given value.

### HasQosRateLimitUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) HasQosRateLimitUsecPerMirroredWriteOp() bool`

HasQosRateLimitUsecPerMirroredWriteOp returns a boolean if a field has been set.

### GetQosRateLimitUsecPerReadOp

`func (o *PodPerformanceByArray) GetQosRateLimitUsecPerReadOp() int64`

GetQosRateLimitUsecPerReadOp returns the QosRateLimitUsecPerReadOp field if non-nil, zero value otherwise.

### GetQosRateLimitUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetQosRateLimitUsecPerReadOpOk() (*int64, bool)`

GetQosRateLimitUsecPerReadOpOk returns a tuple with the QosRateLimitUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQosRateLimitUsecPerReadOp

`func (o *PodPerformanceByArray) SetQosRateLimitUsecPerReadOp(v int64)`

SetQosRateLimitUsecPerReadOp sets QosRateLimitUsecPerReadOp field to given value.

### HasQosRateLimitUsecPerReadOp

`func (o *PodPerformanceByArray) HasQosRateLimitUsecPerReadOp() bool`

HasQosRateLimitUsecPerReadOp returns a boolean if a field has been set.

### GetQosRateLimitUsecPerWriteOp

`func (o *PodPerformanceByArray) GetQosRateLimitUsecPerWriteOp() int64`

GetQosRateLimitUsecPerWriteOp returns the QosRateLimitUsecPerWriteOp field if non-nil, zero value otherwise.

### GetQosRateLimitUsecPerWriteOpOk

`func (o *PodPerformanceByArray) GetQosRateLimitUsecPerWriteOpOk() (*int64, bool)`

GetQosRateLimitUsecPerWriteOpOk returns a tuple with the QosRateLimitUsecPerWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQosRateLimitUsecPerWriteOp

`func (o *PodPerformanceByArray) SetQosRateLimitUsecPerWriteOp(v int64)`

SetQosRateLimitUsecPerWriteOp sets QosRateLimitUsecPerWriteOp field to given value.

### HasQosRateLimitUsecPerWriteOp

`func (o *PodPerformanceByArray) HasQosRateLimitUsecPerWriteOp() bool`

HasQosRateLimitUsecPerWriteOp returns a boolean if a field has been set.

### GetQosSchedulingUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) GetQosSchedulingUsecPerMirroredWriteOp() int64`

GetQosSchedulingUsecPerMirroredWriteOp returns the QosSchedulingUsecPerMirroredWriteOp field if non-nil, zero value otherwise.

### GetQosSchedulingUsecPerMirroredWriteOpOk

`func (o *PodPerformanceByArray) GetQosSchedulingUsecPerMirroredWriteOpOk() (*int64, bool)`

GetQosSchedulingUsecPerMirroredWriteOpOk returns a tuple with the QosSchedulingUsecPerMirroredWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQosSchedulingUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) SetQosSchedulingUsecPerMirroredWriteOp(v int64)`

SetQosSchedulingUsecPerMirroredWriteOp sets QosSchedulingUsecPerMirroredWriteOp field to given value.

### HasQosSchedulingUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) HasQosSchedulingUsecPerMirroredWriteOp() bool`

HasQosSchedulingUsecPerMirroredWriteOp returns a boolean if a field has been set.

### GetQosSchedulingUsecPerReadOp

`func (o *PodPerformanceByArray) GetQosSchedulingUsecPerReadOp() int64`

GetQosSchedulingUsecPerReadOp returns the QosSchedulingUsecPerReadOp field if non-nil, zero value otherwise.

### GetQosSchedulingUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetQosSchedulingUsecPerReadOpOk() (*int64, bool)`

GetQosSchedulingUsecPerReadOpOk returns a tuple with the QosSchedulingUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQosSchedulingUsecPerReadOp

`func (o *PodPerformanceByArray) SetQosSchedulingUsecPerReadOp(v int64)`

SetQosSchedulingUsecPerReadOp sets QosSchedulingUsecPerReadOp field to given value.

### HasQosSchedulingUsecPerReadOp

`func (o *PodPerformanceByArray) HasQosSchedulingUsecPerReadOp() bool`

HasQosSchedulingUsecPerReadOp returns a boolean if a field has been set.

### GetQosSchedulingUsecPerWriteOp

`func (o *PodPerformanceByArray) GetQosSchedulingUsecPerWriteOp() int64`

GetQosSchedulingUsecPerWriteOp returns the QosSchedulingUsecPerWriteOp field if non-nil, zero value otherwise.

### GetQosSchedulingUsecPerWriteOpOk

`func (o *PodPerformanceByArray) GetQosSchedulingUsecPerWriteOpOk() (*int64, bool)`

GetQosSchedulingUsecPerWriteOpOk returns a tuple with the QosSchedulingUsecPerWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQosSchedulingUsecPerWriteOp

`func (o *PodPerformanceByArray) SetQosSchedulingUsecPerWriteOp(v int64)`

SetQosSchedulingUsecPerWriteOp sets QosSchedulingUsecPerWriteOp field to given value.

### HasQosSchedulingUsecPerWriteOp

`func (o *PodPerformanceByArray) HasQosSchedulingUsecPerWriteOp() bool`

HasQosSchedulingUsecPerWriteOp returns a boolean if a field has been set.

### GetQueueUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) GetQueueUsecPerMirroredWriteOp() int64`

GetQueueUsecPerMirroredWriteOp returns the QueueUsecPerMirroredWriteOp field if non-nil, zero value otherwise.

### GetQueueUsecPerMirroredWriteOpOk

`func (o *PodPerformanceByArray) GetQueueUsecPerMirroredWriteOpOk() (*int64, bool)`

GetQueueUsecPerMirroredWriteOpOk returns a tuple with the QueueUsecPerMirroredWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) SetQueueUsecPerMirroredWriteOp(v int64)`

SetQueueUsecPerMirroredWriteOp sets QueueUsecPerMirroredWriteOp field to given value.

### HasQueueUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) HasQueueUsecPerMirroredWriteOp() bool`

HasQueueUsecPerMirroredWriteOp returns a boolean if a field has been set.

### GetQueueUsecPerReadOp

`func (o *PodPerformanceByArray) GetQueueUsecPerReadOp() int64`

GetQueueUsecPerReadOp returns the QueueUsecPerReadOp field if non-nil, zero value otherwise.

### GetQueueUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetQueueUsecPerReadOpOk() (*int64, bool)`

GetQueueUsecPerReadOpOk returns a tuple with the QueueUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUsecPerReadOp

`func (o *PodPerformanceByArray) SetQueueUsecPerReadOp(v int64)`

SetQueueUsecPerReadOp sets QueueUsecPerReadOp field to given value.

### HasQueueUsecPerReadOp

`func (o *PodPerformanceByArray) HasQueueUsecPerReadOp() bool`

HasQueueUsecPerReadOp returns a boolean if a field has been set.

### GetQueueUsecPerWriteOp

`func (o *PodPerformanceByArray) GetQueueUsecPerWriteOp() int64`

GetQueueUsecPerWriteOp returns the QueueUsecPerWriteOp field if non-nil, zero value otherwise.

### GetQueueUsecPerWriteOpOk

`func (o *PodPerformanceByArray) GetQueueUsecPerWriteOpOk() (*int64, bool)`

GetQueueUsecPerWriteOpOk returns a tuple with the QueueUsecPerWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUsecPerWriteOp

`func (o *PodPerformanceByArray) SetQueueUsecPerWriteOp(v int64)`

SetQueueUsecPerWriteOp sets QueueUsecPerWriteOp field to given value.

### HasQueueUsecPerWriteOp

`func (o *PodPerformanceByArray) HasQueueUsecPerWriteOp() bool`

HasQueueUsecPerWriteOp returns a boolean if a field has been set.

### GetReadBytesPerSec

`func (o *PodPerformanceByArray) GetReadBytesPerSec() int64`

GetReadBytesPerSec returns the ReadBytesPerSec field if non-nil, zero value otherwise.

### GetReadBytesPerSecOk

`func (o *PodPerformanceByArray) GetReadBytesPerSecOk() (*int64, bool)`

GetReadBytesPerSecOk returns a tuple with the ReadBytesPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadBytesPerSec

`func (o *PodPerformanceByArray) SetReadBytesPerSec(v int64)`

SetReadBytesPerSec sets ReadBytesPerSec field to given value.

### HasReadBytesPerSec

`func (o *PodPerformanceByArray) HasReadBytesPerSec() bool`

HasReadBytesPerSec returns a boolean if a field has been set.

### GetReadCacheHitRatio

`func (o *PodPerformanceByArray) GetReadCacheHitRatio() float32`

GetReadCacheHitRatio returns the ReadCacheHitRatio field if non-nil, zero value otherwise.

### GetReadCacheHitRatioOk

`func (o *PodPerformanceByArray) GetReadCacheHitRatioOk() (*float32, bool)`

GetReadCacheHitRatioOk returns a tuple with the ReadCacheHitRatio field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadCacheHitRatio

`func (o *PodPerformanceByArray) SetReadCacheHitRatio(v float32)`

SetReadCacheHitRatio sets ReadCacheHitRatio field to given value.

### HasReadCacheHitRatio

`func (o *PodPerformanceByArray) HasReadCacheHitRatio() bool`

HasReadCacheHitRatio returns a boolean if a field has been set.

### GetReadsPerSec

`func (o *PodPerformanceByArray) GetReadsPerSec() int64`

GetReadsPerSec returns the ReadsPerSec field if non-nil, zero value otherwise.

### GetReadsPerSecOk

`func (o *PodPerformanceByArray) GetReadsPerSecOk() (*int64, bool)`

GetReadsPerSecOk returns a tuple with the ReadsPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadsPerSec

`func (o *PodPerformanceByArray) SetReadsPerSec(v int64)`

SetReadsPerSec sets ReadsPerSec field to given value.

### HasReadsPerSec

`func (o *PodPerformanceByArray) HasReadsPerSec() bool`

HasReadsPerSec returns a boolean if a field has been set.

### GetSanUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) GetSanUsecPerMirroredWriteOp() int64`

GetSanUsecPerMirroredWriteOp returns the SanUsecPerMirroredWriteOp field if non-nil, zero value otherwise.

### GetSanUsecPerMirroredWriteOpOk

`func (o *PodPerformanceByArray) GetSanUsecPerMirroredWriteOpOk() (*int64, bool)`

GetSanUsecPerMirroredWriteOpOk returns a tuple with the SanUsecPerMirroredWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSanUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) SetSanUsecPerMirroredWriteOp(v int64)`

SetSanUsecPerMirroredWriteOp sets SanUsecPerMirroredWriteOp field to given value.

### HasSanUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) HasSanUsecPerMirroredWriteOp() bool`

HasSanUsecPerMirroredWriteOp returns a boolean if a field has been set.

### GetSanUsecPerReadOp

`func (o *PodPerformanceByArray) GetSanUsecPerReadOp() int64`

GetSanUsecPerReadOp returns the SanUsecPerReadOp field if non-nil, zero value otherwise.

### GetSanUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetSanUsecPerReadOpOk() (*int64, bool)`

GetSanUsecPerReadOpOk returns a tuple with the SanUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSanUsecPerReadOp

`func (o *PodPerformanceByArray) SetSanUsecPerReadOp(v int64)`

SetSanUsecPerReadOp sets SanUsecPerReadOp field to given value.

### HasSanUsecPerReadOp

`func (o *PodPerformanceByArray) HasSanUsecPerReadOp() bool`

HasSanUsecPerReadOp returns a boolean if a field has been set.

### GetSanUsecPerWriteOp

`func (o *PodPerformanceByArray) GetSanUsecPerWriteOp() int64`

GetSanUsecPerWriteOp returns the SanUsecPerWriteOp field if non-nil, zero value otherwise.

### GetSanUsecPerWriteOpOk

`func (o *PodPerformanceByArray) GetSanUsecPerWriteOpOk() (*int64, bool)`

GetSanUsecPerWriteOpOk returns a tuple with the SanUsecPerWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSanUsecPerWriteOp

`func (o *PodPerformanceByArray) SetSanUsecPerWriteOp(v int64)`

SetSanUsecPerWriteOp sets SanUsecPerWriteOp field to given value.

### HasSanUsecPerWriteOp

`func (o *PodPerformanceByArray) HasSanUsecPerWriteOp() bool`

HasSanUsecPerWriteOp returns a boolean if a field has been set.

### GetServiceUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) GetServiceUsecPerMirroredWriteOp() int64`

GetServiceUsecPerMirroredWriteOp returns the ServiceUsecPerMirroredWriteOp field if non-nil, zero value otherwise.

### GetServiceUsecPerMirroredWriteOpOk

`func (o *PodPerformanceByArray) GetServiceUsecPerMirroredWriteOpOk() (*int64, bool)`

GetServiceUsecPerMirroredWriteOpOk returns a tuple with the ServiceUsecPerMirroredWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) SetServiceUsecPerMirroredWriteOp(v int64)`

SetServiceUsecPerMirroredWriteOp sets ServiceUsecPerMirroredWriteOp field to given value.

### HasServiceUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) HasServiceUsecPerMirroredWriteOp() bool`

HasServiceUsecPerMirroredWriteOp returns a boolean if a field has been set.

### GetServiceUsecPerReadOp

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOp() int64`

GetServiceUsecPerReadOp returns the ServiceUsecPerReadOp field if non-nil, zero value otherwise.

### GetServiceUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOpOk() (*int64, bool)`

GetServiceUsecPerReadOpOk returns a tuple with the ServiceUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceUsecPerReadOp

`func (o *PodPerformanceByArray) SetServiceUsecPerReadOp(v int64)`

SetServiceUsecPerReadOp sets ServiceUsecPerReadOp field to given value.

### HasServiceUsecPerReadOp

`func (o *PodPerformanceByArray) HasServiceUsecPerReadOp() bool`

HasServiceUsecPerReadOp returns a boolean if a field has been set.

### GetServiceUsecPerReadOpCacheReduction

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOpCacheReduction() float32`

GetServiceUsecPerReadOpCacheReduction returns the ServiceUsecPerReadOpCacheReduction field if non-nil, zero value otherwise.

### GetServiceUsecPerReadOpCacheReductionOk

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOpCacheReductionOk() (*float32, bool)`

GetServiceUsecPerReadOpCacheReductionOk returns a tuple with the ServiceUsecPerReadOpCacheReduction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceUsecPerReadOpCacheReduction

`func (o *PodPerformanceByArray) SetServiceUsecPerReadOpCacheReduction(v float32)`

SetServiceUsecPerReadOpCacheReduction sets ServiceUsecPerReadOpCacheReduction field to given value.

### HasServiceUsecPerReadOpCacheReduction

`func (o *PodPerformanceByArray) HasServiceUsecPerReadOpCacheReduction() bool`

HasServiceUsecPerReadOpCacheReduction returns a boolean if a field has been set.

### GetServiceUsecPerReadOpCached

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOpCached() int64`

GetServiceUsecPerReadOpCached returns the ServiceUsecPerReadOpCached field if non-nil, zero value otherwise.

### GetServiceUsecPerReadOpCachedOk

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOpCachedOk() (*int64, bool)`

GetServiceUsecPerReadOpCachedOk returns a tuple with the ServiceUsecPerReadOpCached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceUsecPerReadOpCached

`func (o *PodPerformanceByArray) SetServiceUsecPerReadOpCached(v int64)`

SetServiceUsecPerReadOpCached sets ServiceUsecPerReadOpCached field to given value.

### HasServiceUsecPerReadOpCached

`func (o *PodPerformanceByArray) HasServiceUsecPerReadOpCached() bool`

HasServiceUsecPerReadOpCached returns a boolean if a field has been set.

### GetServiceUsecPerReadOpNonCached

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOpNonCached() int64`

GetServiceUsecPerReadOpNonCached returns the ServiceUsecPerReadOpNonCached field if non-nil, zero value otherwise.

### GetServiceUsecPerReadOpNonCachedOk

`func (o *PodPerformanceByArray) GetServiceUsecPerReadOpNonCachedOk() (*int64, bool)`

GetServiceUsecPerReadOpNonCachedOk returns a tuple with the ServiceUsecPerReadOpNonCached field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceUsecPerReadOpNonCached

`func (o *PodPerformanceByArray) SetServiceUsecPerReadOpNonCached(v int64)`

SetServiceUsecPerReadOpNonCached sets ServiceUsecPerReadOpNonCached field to given value.

### HasServiceUsecPerReadOpNonCached

`func (o *PodPerformanceByArray) HasServiceUsecPerReadOpNonCached() bool`

HasServiceUsecPerReadOpNonCached returns a boolean if a field has been set.

### GetServiceUsecPerWriteOp

`func (o *PodPerformanceByArray) GetServiceUsecPerWriteOp() int64`

GetServiceUsecPerWriteOp returns the ServiceUsecPerWriteOp field if non-nil, zero value otherwise.

### GetServiceUsecPerWriteOpOk

`func (o *PodPerformanceByArray) GetServiceUsecPerWriteOpOk() (*int64, bool)`

GetServiceUsecPerWriteOpOk returns a tuple with the ServiceUsecPerWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceUsecPerWriteOp

`func (o *PodPerformanceByArray) SetServiceUsecPerWriteOp(v int64)`

SetServiceUsecPerWriteOp sets ServiceUsecPerWriteOp field to given value.

### HasServiceUsecPerWriteOp

`func (o *PodPerformanceByArray) HasServiceUsecPerWriteOp() bool`

HasServiceUsecPerWriteOp returns a boolean if a field has been set.

### GetTime

`func (o *PodPerformanceByArray) GetTime() int64`

GetTime returns the Time field if non-nil, zero value otherwise.

### GetTimeOk

`func (o *PodPerformanceByArray) GetTimeOk() (*int64, bool)`

GetTimeOk returns a tuple with the Time field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTime

`func (o *PodPerformanceByArray) SetTime(v int64)`

SetTime sets Time field to given value.

### HasTime

`func (o *PodPerformanceByArray) HasTime() bool`

HasTime returns a boolean if a field has been set.

### GetUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) GetUsecPerMirroredWriteOp() int64`

GetUsecPerMirroredWriteOp returns the UsecPerMirroredWriteOp field if non-nil, zero value otherwise.

### GetUsecPerMirroredWriteOpOk

`func (o *PodPerformanceByArray) GetUsecPerMirroredWriteOpOk() (*int64, bool)`

GetUsecPerMirroredWriteOpOk returns a tuple with the UsecPerMirroredWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) SetUsecPerMirroredWriteOp(v int64)`

SetUsecPerMirroredWriteOp sets UsecPerMirroredWriteOp field to given value.

### HasUsecPerMirroredWriteOp

`func (o *PodPerformanceByArray) HasUsecPerMirroredWriteOp() bool`

HasUsecPerMirroredWriteOp returns a boolean if a field has been set.

### GetUsecPerReadOp

`func (o *PodPerformanceByArray) GetUsecPerReadOp() int64`

GetUsecPerReadOp returns the UsecPerReadOp field if non-nil, zero value otherwise.

### GetUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetUsecPerReadOpOk() (*int64, bool)`

GetUsecPerReadOpOk returns a tuple with the UsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsecPerReadOp

`func (o *PodPerformanceByArray) SetUsecPerReadOp(v int64)`

SetUsecPerReadOp sets UsecPerReadOp field to given value.

### HasUsecPerReadOp

`func (o *PodPerformanceByArray) HasUsecPerReadOp() bool`

HasUsecPerReadOp returns a boolean if a field has been set.

### GetUsecPerWriteOp

`func (o *PodPerformanceByArray) GetUsecPerWriteOp() int64`

GetUsecPerWriteOp returns the UsecPerWriteOp field if non-nil, zero value otherwise.

### GetUsecPerWriteOpOk

`func (o *PodPerformanceByArray) GetUsecPerWriteOpOk() (*int64, bool)`

GetUsecPerWriteOpOk returns a tuple with the UsecPerWriteOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsecPerWriteOp

`func (o *PodPerformanceByArray) SetUsecPerWriteOp(v int64)`

SetUsecPerWriteOp sets UsecPerWriteOp field to given value.

### HasUsecPerWriteOp

`func (o *PodPerformanceByArray) HasUsecPerWriteOp() bool`

HasUsecPerWriteOp returns a boolean if a field has been set.

### GetWriteBytesPerSec

`func (o *PodPerformanceByArray) GetWriteBytesPerSec() int64`

GetWriteBytesPerSec returns the WriteBytesPerSec field if non-nil, zero value otherwise.

### GetWriteBytesPerSecOk

`func (o *PodPerformanceByArray) GetWriteBytesPerSecOk() (*int64, bool)`

GetWriteBytesPerSecOk returns a tuple with the WriteBytesPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWriteBytesPerSec

`func (o *PodPerformanceByArray) SetWriteBytesPerSec(v int64)`

SetWriteBytesPerSec sets WriteBytesPerSec field to given value.

### HasWriteBytesPerSec

`func (o *PodPerformanceByArray) HasWriteBytesPerSec() bool`

HasWriteBytesPerSec returns a boolean if a field has been set.

### GetWritesPerSec

`func (o *PodPerformanceByArray) GetWritesPerSec() int64`

GetWritesPerSec returns the WritesPerSec field if non-nil, zero value otherwise.

### GetWritesPerSecOk

`func (o *PodPerformanceByArray) GetWritesPerSecOk() (*int64, bool)`

GetWritesPerSecOk returns a tuple with the WritesPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWritesPerSec

`func (o *PodPerformanceByArray) SetWritesPerSec(v int64)`

SetWritesPerSec sets WritesPerSec field to given value.

### HasWritesPerSec

`func (o *PodPerformanceByArray) HasWritesPerSec() bool`

HasWritesPerSec returns a boolean if a field has been set.

### GetMirroredOthersPerSec

`func (o *PodPerformanceByArray) GetMirroredOthersPerSec() int64`

GetMirroredOthersPerSec returns the MirroredOthersPerSec field if non-nil, zero value otherwise.

### GetMirroredOthersPerSecOk

`func (o *PodPerformanceByArray) GetMirroredOthersPerSecOk() (*int64, bool)`

GetMirroredOthersPerSecOk returns a tuple with the MirroredOthersPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMirroredOthersPerSec

`func (o *PodPerformanceByArray) SetMirroredOthersPerSec(v int64)`

SetMirroredOthersPerSec sets MirroredOthersPerSec field to given value.

### HasMirroredOthersPerSec

`func (o *PodPerformanceByArray) HasMirroredOthersPerSec() bool`

HasMirroredOthersPerSec returns a boolean if a field has been set.

### GetOthersPerSec

`func (o *PodPerformanceByArray) GetOthersPerSec() int64`

GetOthersPerSec returns the OthersPerSec field if non-nil, zero value otherwise.

### GetOthersPerSecOk

`func (o *PodPerformanceByArray) GetOthersPerSecOk() (*int64, bool)`

GetOthersPerSecOk returns a tuple with the OthersPerSec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOthersPerSec

`func (o *PodPerformanceByArray) SetOthersPerSec(v int64)`

SetOthersPerSec sets OthersPerSec field to given value.

### HasOthersPerSec

`func (o *PodPerformanceByArray) HasOthersPerSec() bool`

HasOthersPerSec returns a boolean if a field has been set.

### GetUsecPerMirroredOtherOp

`func (o *PodPerformanceByArray) GetUsecPerMirroredOtherOp() int64`

GetUsecPerMirroredOtherOp returns the UsecPerMirroredOtherOp field if non-nil, zero value otherwise.

### GetUsecPerMirroredOtherOpOk

`func (o *PodPerformanceByArray) GetUsecPerMirroredOtherOpOk() (*int64, bool)`

GetUsecPerMirroredOtherOpOk returns a tuple with the UsecPerMirroredOtherOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsecPerMirroredOtherOp

`func (o *PodPerformanceByArray) SetUsecPerMirroredOtherOp(v int64)`

SetUsecPerMirroredOtherOp sets UsecPerMirroredOtherOp field to given value.

### HasUsecPerMirroredOtherOp

`func (o *PodPerformanceByArray) HasUsecPerMirroredOtherOp() bool`

HasUsecPerMirroredOtherOp returns a boolean if a field has been set.

### GetUsecPerOtherOp

`func (o *PodPerformanceByArray) GetUsecPerOtherOp() int64`

GetUsecPerOtherOp returns the UsecPerOtherOp field if non-nil, zero value otherwise.

### GetUsecPerOtherOpOk

`func (o *PodPerformanceByArray) GetUsecPerOtherOpOk() (*int64, bool)`

GetUsecPerOtherOpOk returns a tuple with the UsecPerOtherOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsecPerOtherOp

`func (o *PodPerformanceByArray) SetUsecPerOtherOp(v int64)`

SetUsecPerOtherOp sets UsecPerOtherOp field to given value.

### HasUsecPerOtherOp

`func (o *PodPerformanceByArray) HasUsecPerOtherOp() bool`

HasUsecPerOtherOp returns a boolean if a field has been set.

### GetAntivirusPolicyEvaluationUsecPerReadOp

`func (o *PodPerformanceByArray) GetAntivirusPolicyEvaluationUsecPerReadOp() int64`

GetAntivirusPolicyEvaluationUsecPerReadOp returns the AntivirusPolicyEvaluationUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusPolicyEvaluationUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetAntivirusPolicyEvaluationUsecPerReadOpOk() (*int64, bool)`

GetAntivirusPolicyEvaluationUsecPerReadOpOk returns a tuple with the AntivirusPolicyEvaluationUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusPolicyEvaluationUsecPerReadOp

`func (o *PodPerformanceByArray) SetAntivirusPolicyEvaluationUsecPerReadOp(v int64)`

SetAntivirusPolicyEvaluationUsecPerReadOp sets AntivirusPolicyEvaluationUsecPerReadOp field to given value.

### HasAntivirusPolicyEvaluationUsecPerReadOp

`func (o *PodPerformanceByArray) HasAntivirusPolicyEvaluationUsecPerReadOp() bool`

HasAntivirusPolicyEvaluationUsecPerReadOp returns a boolean if a field has been set.

### GetAntivirusQueueUsecPerReadOp

`func (o *PodPerformanceByArray) GetAntivirusQueueUsecPerReadOp() int64`

GetAntivirusQueueUsecPerReadOp returns the AntivirusQueueUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusQueueUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetAntivirusQueueUsecPerReadOpOk() (*int64, bool)`

GetAntivirusQueueUsecPerReadOpOk returns a tuple with the AntivirusQueueUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusQueueUsecPerReadOp

`func (o *PodPerformanceByArray) SetAntivirusQueueUsecPerReadOp(v int64)`

SetAntivirusQueueUsecPerReadOp sets AntivirusQueueUsecPerReadOp field to given value.

### HasAntivirusQueueUsecPerReadOp

`func (o *PodPerformanceByArray) HasAntivirusQueueUsecPerReadOp() bool`

HasAntivirusQueueUsecPerReadOp returns a boolean if a field has been set.

### GetAntivirusScanUsecPerReadOp

`func (o *PodPerformanceByArray) GetAntivirusScanUsecPerReadOp() int64`

GetAntivirusScanUsecPerReadOp returns the AntivirusScanUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusScanUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetAntivirusScanUsecPerReadOpOk() (*int64, bool)`

GetAntivirusScanUsecPerReadOpOk returns a tuple with the AntivirusScanUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusScanUsecPerReadOp

`func (o *PodPerformanceByArray) SetAntivirusScanUsecPerReadOp(v int64)`

SetAntivirusScanUsecPerReadOp sets AntivirusScanUsecPerReadOp field to given value.

### HasAntivirusScanUsecPerReadOp

`func (o *PodPerformanceByArray) HasAntivirusScanUsecPerReadOp() bool`

HasAntivirusScanUsecPerReadOp returns a boolean if a field has been set.

### GetAntivirusUsecPerReadOp

`func (o *PodPerformanceByArray) GetAntivirusUsecPerReadOp() int64`

GetAntivirusUsecPerReadOp returns the AntivirusUsecPerReadOp field if non-nil, zero value otherwise.

### GetAntivirusUsecPerReadOpOk

`func (o *PodPerformanceByArray) GetAntivirusUsecPerReadOpOk() (*int64, bool)`

GetAntivirusUsecPerReadOpOk returns a tuple with the AntivirusUsecPerReadOp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAntivirusUsecPerReadOp

`func (o *PodPerformanceByArray) SetAntivirusUsecPerReadOp(v int64)`

SetAntivirusUsecPerReadOp sets AntivirusUsecPerReadOp field to given value.

### HasAntivirusUsecPerReadOp

`func (o *PodPerformanceByArray) HasAntivirusUsecPerReadOp() bool`

HasAntivirusUsecPerReadOp returns a boolean if a field has been set.

### GetId

`func (o *PodPerformanceByArray) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PodPerformanceByArray) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PodPerformanceByArray) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *PodPerformanceByArray) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *PodPerformanceByArray) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PodPerformanceByArray) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PodPerformanceByArray) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PodPerformanceByArray) HasName() bool`

HasName returns a boolean if a field has been set.

### GetContext

`func (o *PodPerformanceByArray) GetContext() FixedReferenceWithType`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *PodPerformanceByArray) GetContextOk() (*FixedReferenceWithType, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *PodPerformanceByArray) SetContext(v FixedReferenceWithType)`

SetContext sets Context field to given value.

### HasContext

`func (o *PodPerformanceByArray) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetArray

`func (o *PodPerformanceByArray) GetArray() Resource`

GetArray returns the Array field if non-nil, zero value otherwise.

### GetArrayOk

`func (o *PodPerformanceByArray) GetArrayOk() (*Resource, bool)`

GetArrayOk returns a tuple with the Array field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArray

`func (o *PodPerformanceByArray) SetArray(v Resource)`

SetArray sets Array field to given value.

### HasArray

`func (o *PodPerformanceByArray) HasArray() bool`

HasArray returns a boolean if a field has been set.

### GetMember

`func (o *PodPerformanceByArray) GetMember() FixedReferenceWithType`

GetMember returns the Member field if non-nil, zero value otherwise.

### GetMemberOk

`func (o *PodPerformanceByArray) GetMemberOk() (*FixedReferenceWithType, bool)`

GetMemberOk returns a tuple with the Member field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMember

`func (o *PodPerformanceByArray) SetMember(v FixedReferenceWithType)`

SetMember sets Member field to given value.

### HasMember

`func (o *PodPerformanceByArray) HasMember() bool`

HasMember returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


