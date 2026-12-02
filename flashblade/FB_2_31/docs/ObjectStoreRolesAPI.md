# \ObjectStoreRolesAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ObjectStoreRolesDelete**](ObjectStoreRolesAPI.md#ObjectStoreRolesDelete) | **Delete** /api/2.31/object-store-roles | DELETE object-store-roles
[**ObjectStoreRolesGet**](ObjectStoreRolesAPI.md#ObjectStoreRolesGet) | **Get** /api/2.31/object-store-roles | GET object-store-roles
[**ObjectStoreRolesObjectStoreAccessPoliciesDelete**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreAccessPoliciesDelete) | **Delete** /api/2.31/object-store-roles/object-store-access-policies | DELETE object-store-roles/object-store-access-policies
[**ObjectStoreRolesObjectStoreAccessPoliciesGet**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreAccessPoliciesGet) | **Get** /api/2.31/object-store-roles/object-store-access-policies | GET object-store-roles/object-store-access-policies
[**ObjectStoreRolesObjectStoreAccessPoliciesPost**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreAccessPoliciesPost) | **Post** /api/2.31/object-store-roles/object-store-access-policies | POST object-store-roles/object-store-access-policies
[**ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet) | **Get** /api/2.31/object-store-roles/object-store-trust-policies/download | GET object-store-roles/object-store-trust-policies/download
[**ObjectStoreRolesObjectStoreTrustPoliciesGet**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesGet) | **Get** /api/2.31/object-store-roles/object-store-trust-policies | GET object-store-roles/object-store-trust-policies
[**ObjectStoreRolesObjectStoreTrustPoliciesRulesDelete**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesRulesDelete) | **Delete** /api/2.31/object-store-roles/object-store-trust-policies/rules | DELETE object-store-roles/object-store-trust-policies/rules
[**ObjectStoreRolesObjectStoreTrustPoliciesRulesGet**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesRulesGet) | **Get** /api/2.31/object-store-roles/object-store-trust-policies/rules | GET object-store-roles/object-store-trust-policies/rules
[**ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch) | **Patch** /api/2.31/object-store-roles/object-store-trust-policies/rules | PATCH object-store-roles/object-store-trust-policies/rules
[**ObjectStoreRolesObjectStoreTrustPoliciesRulesPost**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesRulesPost) | **Post** /api/2.31/object-store-roles/object-store-trust-policies/rules | POST object-store-roles/object-store-trust-policies/rules
[**ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch) | **Patch** /api/2.31/object-store-roles/object-store-trust-policies/upload | PATCH object-store-roles/object-store-trust-policies/upload
[**ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch**](ObjectStoreRolesAPI.md#ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch) | **Patch** /api/2.31/object-store-roles/object-store-trust-policies/upload/test | PATCH object-store-roles/object-store-trust-policies/upload/test
[**ObjectStoreRolesPatch**](ObjectStoreRolesAPI.md#ObjectStoreRolesPatch) | **Patch** /api/2.31/object-store-roles | PATCH object-store-roles
[**ObjectStoreRolesPost**](ObjectStoreRolesAPI.md#ObjectStoreRolesPost) | **Post** /api/2.31/object-store-roles | POST object-store-roles



## ObjectStoreRolesDelete

> ObjectStoreRolesDelete(ctx).XRequestID(xRequestID).ContextNames(contextNames).Ids(ids).Names(names).Execute()

DELETE object-store-roles



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesDelete(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **ids** | **[]string** | Performs the operation on the single resource specified by ID. Only one value is supported; specifying multiple IDs in comma-separated format is not allowed. The &#x60;ids&#x60; or &#x60;names&#x60; parameter is required, but they cannot be set together.  | 
 **names** | **[]string** | Performs the operation on the single resource specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;ids&#x60; or &#x60;names&#x60; parameter is required, but they cannot be set together.  | 

### Return type

 (empty response body)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesGet

> ObjectStoreRoleGetResponse ObjectStoreRolesGet(ctx).XRequestID(xRequestID).AllowErrors(allowErrors).ContextNames(contextNames).ContinuationToken(continuationToken).Filter(filter).Ids(ids).Limit(limit).Names(names).Offset(offset).Sort(sort).Execute()

GET object-store-roles



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesGet(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesGet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesGet`: ObjectStoreRoleGetResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **allowErrors** | **bool** | If set to &#x60;true&#x60;, the API will allow the operation to continue even if there are errors. Any errors will be returned in the &#x60;errors&#x60; field of the response. If set to &#x60;false&#x60;, the operation will fail if there are any errors.  | [default to false]
 **contextNames** | **[]string** | Performs the operation on the unique contexts specified.  If specified, each context name must be the name of an array in the same fleet or the name of the fleet itself.  If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  | 
 **continuationToken** | **string** | A token used to retrieve the next page of data with some consistency guaranteed. The token is a Base64 encoded value. Set &#x60;continuation_token&#x60; to the system-generated token taken from the &#x60;x-next-token&#x60; header field of the response. A query has reached its last page when the response does not include a token. Pagination requires the &#x60;limit&#x60; and &#x60;continuation_token&#x60; query parameters.  | 
 **filter** | **string** | Narrows down the results to only the response objects that satisfy the filter criteria.  | 
 **ids** | **[]string** | A comma-separated list of resource IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;name&#x60; or &#x60;names&#x60; query parameters.  | 
 **limit** | **int32** | Limits the size of the response to the specified number of objects on each page. To return the total number of resources, set &#x60;limit&#x3D;0&#x60;. The total number of resources is returned as a &#x60;total_item_count&#x60; value. If the page size requested is larger than the system maximum limit, the server returns the maximum limit, disregarding the requested page size.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **offset** | **int32** | The offset of the first resource to return from a collection.  | 
 **sort** | **[]string** | Sort the response by the specified fields (in descending order if &#39;-&#39; is appended to the field name). NOTE: If you provide a sort you will not get a &#x60;continuation_token&#x60; in the response.  | 

### Return type

[**ObjectStoreRoleGetResponse**](ObjectStoreRoleGetResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreAccessPoliciesDelete

> ObjectStoreRolesObjectStoreAccessPoliciesDelete(ctx).XRequestID(xRequestID).ContextNames(contextNames).MemberIds(memberIds).MemberNames(memberNames).PolicyIds(policyIds).PolicyNames(policyNames).Execute()

DELETE object-store-roles/object-store-access-policies



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesDelete(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreAccessPoliciesDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **memberIds** | **[]string** | A comma-separated list of member IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;member_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;member_names&#x60; query parameter.  | 
 **memberNames** | **[]string** | A comma-separated list of member names.  | 
 **policyIds** | **[]string** | A comma-separated list of policy IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;policy_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;policy_names&#x60; query parameter.  | 
 **policyNames** | **[]string** | A comma-separated list of policy names.  | 

### Return type

 (empty response body)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreAccessPoliciesGet

> PolicyMemberContextGetResponse ObjectStoreRolesObjectStoreAccessPoliciesGet(ctx).XRequestID(xRequestID).AllowErrors(allowErrors).ContextNames(contextNames).ContinuationToken(continuationToken).Filter(filter).Limit(limit).MemberIds(memberIds).MemberNames(memberNames).Offset(offset).PolicyIds(policyIds).PolicyNames(policyNames).Sort(sort).Execute()

GET object-store-roles/object-store-access-policies



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesGet(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesGet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreAccessPoliciesGet`: PolicyMemberContextGetResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreAccessPoliciesGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **allowErrors** | **bool** | If set to &#x60;true&#x60;, the API will allow the operation to continue even if there are errors. Any errors will be returned in the &#x60;errors&#x60; field of the response. If set to &#x60;false&#x60;, the operation will fail if there are any errors.  | [default to false]
 **contextNames** | **[]string** | Performs the operation on the unique contexts specified.  If specified, each context name must be the name of an array in the same fleet or the name of the fleet itself.  If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  | 
 **continuationToken** | **string** | A token used to retrieve the next page of data with some consistency guaranteed. The token is a Base64 encoded value. Set &#x60;continuation_token&#x60; to the system-generated token taken from the &#x60;x-next-token&#x60; header field of the response. A query has reached its last page when the response does not include a token. Pagination requires the &#x60;limit&#x60; and &#x60;continuation_token&#x60; query parameters.  | 
 **filter** | **string** | Narrows down the results to only the response objects that satisfy the filter criteria.  | 
 **limit** | **int32** | Limits the size of the response to the specified number of objects on each page. To return the total number of resources, set &#x60;limit&#x3D;0&#x60;. The total number of resources is returned as a &#x60;total_item_count&#x60; value. If the page size requested is larger than the system maximum limit, the server returns the maximum limit, disregarding the requested page size.  | 
 **memberIds** | **[]string** | A comma-separated list of member IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;member_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;member_names&#x60; query parameter.  | 
 **memberNames** | **[]string** | A comma-separated list of member names.  | 
 **offset** | **int32** | The offset of the first resource to return from a collection.  | 
 **policyIds** | **[]string** | A comma-separated list of policy IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;policy_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;policy_names&#x60; query parameter.  | 
 **policyNames** | **[]string** | A comma-separated list of policy names.  | 
 **sort** | **[]string** | Sort the response by the specified fields (in descending order if &#39;-&#39; is appended to the field name). NOTE: If you provide a sort you will not get a &#x60;continuation_token&#x60; in the response.  | 

### Return type

[**PolicyMemberContextGetResponse**](PolicyMemberContextGetResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreAccessPoliciesPost

> PolicyMemberContextResponse ObjectStoreRolesObjectStoreAccessPoliciesPost(ctx).XRequestID(xRequestID).ContextNames(contextNames).MemberIds(memberIds).MemberNames(memberNames).PolicyIds(policyIds).PolicyNames(policyNames).Execute()

POST object-store-roles/object-store-access-policies



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesPost(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesPost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreAccessPoliciesPost`: PolicyMemberContextResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreAccessPoliciesPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreAccessPoliciesPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **memberIds** | **[]string** | A comma-separated list of member IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;member_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;member_names&#x60; query parameter.  | 
 **memberNames** | **[]string** | A comma-separated list of member names.  | 
 **policyIds** | **[]string** | A comma-separated list of policy IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;policy_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;policy_names&#x60; query parameter.  | 
 **policyNames** | **[]string** | A comma-separated list of policy names.  | 

### Return type

[**PolicyMemberContextResponse**](PolicyMemberContextResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet

> string ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet(ctx).XRequestID(xRequestID).Names(names).RoleIds(roleIds).RoleNames(roleNames).Execute()

GET object-store-roles/object-store-trust-policies/download



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet`: string
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesDownloadGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesDownloadGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **roleIds** | **[]string** | A comma-separated list of object store role IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;role_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;role_names&#x60; query parameter.  | 
 **roleNames** | **[]string** | A comma-separated list of object store role names. If there is not at least one resource that matches each of the elements of &#x60;role_names&#x60;, then an error is returned. This cannot be provided together with the &#x60;role_ids&#x60; query parameter.  | 

### Return type

**string**

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesGet

> ObjectStoreTrustPolicyGetResponse ObjectStoreRolesObjectStoreTrustPoliciesGet(ctx).XRequestID(xRequestID).AllowErrors(allowErrors).ContextNames(contextNames).ContinuationToken(continuationToken).Filter(filter).Limit(limit).Names(names).Offset(offset).RoleIds(roleIds).RoleNames(roleNames).Sort(sort).Execute()

GET object-store-roles/object-store-trust-policies



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesGet(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesGet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreTrustPoliciesGet`: ObjectStoreTrustPolicyGetResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **allowErrors** | **bool** | If set to &#x60;true&#x60;, the API will allow the operation to continue even if there are errors. Any errors will be returned in the &#x60;errors&#x60; field of the response. If set to &#x60;false&#x60;, the operation will fail if there are any errors.  | [default to false]
 **contextNames** | **[]string** | Performs the operation on the unique contexts specified.  If specified, each context name must be the name of an array in the same fleet or the name of the fleet itself.  If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  | 
 **continuationToken** | **string** | A token used to retrieve the next page of data with some consistency guaranteed. The token is a Base64 encoded value. Set &#x60;continuation_token&#x60; to the system-generated token taken from the &#x60;x-next-token&#x60; header field of the response. A query has reached its last page when the response does not include a token. Pagination requires the &#x60;limit&#x60; and &#x60;continuation_token&#x60; query parameters.  | 
 **filter** | **string** | Narrows down the results to only the response objects that satisfy the filter criteria.  | 
 **limit** | **int32** | Limits the size of the response to the specified number of objects on each page. To return the total number of resources, set &#x60;limit&#x3D;0&#x60;. The total number of resources is returned as a &#x60;total_item_count&#x60; value. If the page size requested is larger than the system maximum limit, the server returns the maximum limit, disregarding the requested page size.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **offset** | **int32** | The offset of the first resource to return from a collection.  | 
 **roleIds** | **[]string** | A comma-separated list of object store role IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;role_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;role_names&#x60; query parameter.  | 
 **roleNames** | **[]string** | A comma-separated list of object store role names. If there is not at least one resource that matches each of the elements of &#x60;role_names&#x60;, then an error is returned. This cannot be provided together with the &#x60;role_ids&#x60; query parameter.  | 
 **sort** | **[]string** | Sort the response by the specified fields (in descending order if &#39;-&#39; is appended to the field name). NOTE: If you provide a sort you will not get a &#x60;continuation_token&#x60; in the response.  | 

### Return type

[**ObjectStoreTrustPolicyGetResponse**](ObjectStoreTrustPolicyGetResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesRulesDelete

> ObjectStoreRolesObjectStoreTrustPoliciesRulesDelete(ctx).XRequestID(xRequestID).ContextNames(contextNames).Indices(indices).Names(names).PolicyNames(policyNames).RoleIds(roleIds).RoleNames(roleNames).Execute()

DELETE object-store-roles/object-store-trust-policies/rules



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesDelete(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesRulesDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **indices** | **[]int32** | A comma-separated list of resource indices. If there is not at least one resource that matches each of the elements of &#x60;indices&#x60;, then an error is returned.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **policyNames** | **[]string** | Performs the operation on the single policy specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;policy_ids&#x60; or &#x60;policy_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleIds** | **[]string** | Performs the operation on the single object store role specified by ID. Only one value is supported; specifying multiple IDs in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleNames** | **[]string** | Performs the operation on the single object store role specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 

### Return type

 (empty response body)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesRulesGet

> ObjectStoreTrustPolicyRuleGetResponse ObjectStoreRolesObjectStoreTrustPoliciesRulesGet(ctx).XRequestID(xRequestID).AllowErrors(allowErrors).ContextNames(contextNames).ContinuationToken(continuationToken).Filter(filter).Indices(indices).Limit(limit).Names(names).Offset(offset).PolicyNames(policyNames).RoleIds(roleIds).RoleNames(roleNames).Sort(sort).Execute()

GET object-store-roles/object-store-trust-policies/rules



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesGet(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesGet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreTrustPoliciesRulesGet`: ObjectStoreTrustPolicyRuleGetResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesGet`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesRulesGetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **allowErrors** | **bool** | If set to &#x60;true&#x60;, the API will allow the operation to continue even if there are errors. Any errors will be returned in the &#x60;errors&#x60; field of the response. If set to &#x60;false&#x60;, the operation will fail if there are any errors.  | [default to false]
 **contextNames** | **[]string** | Performs the operation on the unique contexts specified.  If specified, each context name must be the name of an array in the same fleet or the name of the fleet itself.  If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  | 
 **continuationToken** | **string** | A token used to retrieve the next page of data with some consistency guaranteed. The token is a Base64 encoded value. Set &#x60;continuation_token&#x60; to the system-generated token taken from the &#x60;x-next-token&#x60; header field of the response. A query has reached its last page when the response does not include a token. Pagination requires the &#x60;limit&#x60; and &#x60;continuation_token&#x60; query parameters.  | 
 **filter** | **string** | Narrows down the results to only the response objects that satisfy the filter criteria.  | 
 **indices** | **[]int32** | A comma-separated list of resource indices. If there is not at least one resource that matches each of the elements of &#x60;indices&#x60;, then an error is returned.  | 
 **limit** | **int32** | Limits the size of the response to the specified number of objects on each page. To return the total number of resources, set &#x60;limit&#x3D;0&#x60;. The total number of resources is returned as a &#x60;total_item_count&#x60; value. If the page size requested is larger than the system maximum limit, the server returns the maximum limit, disregarding the requested page size.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **offset** | **int32** | The offset of the first resource to return from a collection.  | 
 **policyNames** | **[]string** | A comma-separated list of policy names.  | 
 **roleIds** | **[]string** | A comma-separated list of object store role IDs. If after filtering, there is not at least one resource that matches each of the elements of &#x60;role_ids&#x60;, then an error is returned. This cannot be provided together with the &#x60;role_names&#x60; query parameter.  | 
 **roleNames** | **[]string** | A comma-separated list of object store role names. If there is not at least one resource that matches each of the elements of &#x60;role_names&#x60;, then an error is returned. This cannot be provided together with the &#x60;role_ids&#x60; query parameter.  | 
 **sort** | **[]string** | Sort the response by the specified fields (in descending order if &#39;-&#39; is appended to the field name). NOTE: If you provide a sort you will not get a &#x60;continuation_token&#x60; in the response.  | 

### Return type

[**ObjectStoreTrustPolicyRuleGetResponse**](ObjectStoreTrustPolicyRuleGetResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch

> ObjectStoreTrustPolicyRuleResponse ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch(ctx).Rule(rule).XRequestID(xRequestID).ContextNames(contextNames).Indices(indices).Names(names).PolicyNames(policyNames).RoleIds(roleIds).RoleNames(roleNames).Execute()

PATCH object-store-roles/object-store-trust-policies/rules



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch`: ObjectStoreTrustPolicyRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesPatch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesRulesPatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule** | [**TrustPolicyRulePost**](TrustPolicyRulePost.md) |  | 
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **indices** | **[]int32** | A comma-separated list of resource indices. If there is not at least one resource that matches each of the elements of &#x60;indices&#x60;, then an error is returned.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **policyNames** | **[]string** | Performs the operation on the single policy specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;policy_ids&#x60; or &#x60;policy_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleIds** | **[]string** | Performs the operation on the single object store role specified by ID. Only one value is supported; specifying multiple IDs in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleNames** | **[]string** | Performs the operation on the single object store role specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 

### Return type

[**ObjectStoreTrustPolicyRuleResponse**](ObjectStoreTrustPolicyRuleResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesRulesPost

> ObjectStoreTrustPolicyRuleResponse ObjectStoreRolesObjectStoreTrustPoliciesRulesPost(ctx).Rule(rule).XRequestID(xRequestID).ContextNames(contextNames).Names(names).PolicyNames(policyNames).RoleIds(roleIds).RoleNames(roleNames).Execute()

POST object-store-roles/object-store-trust-policies/rules



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesPost(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesPost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreTrustPoliciesRulesPost`: ObjectStoreTrustPolicyRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesRulesPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesRulesPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule** | [**TrustPolicyRulePost**](TrustPolicyRulePost.md) |  | 
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **policyNames** | **[]string** | Performs the operation on the single policy specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;policy_ids&#x60; or &#x60;policy_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleIds** | **[]string** | Performs the operation on the single object store role specified by ID. Only one value is supported; specifying multiple IDs in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleNames** | **[]string** | Performs the operation on the single object store role specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 

### Return type

[**ObjectStoreTrustPolicyRuleResponse**](ObjectStoreTrustPolicyRuleResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch

> ObjectStoreTrustPolicyResponse ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch(ctx).PolicyDocument(policyDocument).XRequestID(xRequestID).ContextNames(contextNames).Names(names).RoleIds(roleIds).RoleNames(roleNames).Execute()

PATCH object-store-roles/object-store-trust-policies/upload



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch`: ObjectStoreTrustPolicyResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesUploadPatch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesUploadPatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **policyDocument** | **string** | The trust policy document to upload. | 
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **names** | **[]string** | Performs the operation on the unique names specified. Enter multiple names in comma-separated format. For example, &#x60;name01,name02&#x60;.  If there is not at least one resource that matches each of the elements of &#x60;names&#x60;, then an error is returned, except when creating new resources.  | 
 **roleIds** | **[]string** | Performs the operation on the single object store role specified by ID. Only one value is supported; specifying multiple IDs in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleNames** | **[]string** | Performs the operation on the single object store role specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 

### Return type

[**ObjectStoreTrustPolicyResponse**](ObjectStoreTrustPolicyResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch

> ObjectStoreTrustPolicyTestResponse ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch(ctx).Policy(policy).XRequestID(xRequestID).ContextNames(contextNames).RoleIds(roleIds).RoleNames(roleNames).Execute()

PATCH object-store-roles/object-store-trust-policies/upload/test



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch`: ObjectStoreTrustPolicyTestResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesObjectStoreTrustPoliciesUploadTestPatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **policy** | [**ObjectStoreTrustPolicyTest**](ObjectStoreTrustPolicyTest.md) | The candidate role-assumption request to test. | 
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **roleIds** | **[]string** | Performs the operation on the single object store role specified by ID. Only one value is supported; specifying multiple IDs in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 
 **roleNames** | **[]string** | Performs the operation on the single object store role specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;role_ids&#x60; or &#x60;role_names&#x60; parameter is required, but they cannot be set together.  | 

### Return type

[**ObjectStoreTrustPolicyTestResponse**](ObjectStoreTrustPolicyTestResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesPatch

> ObjectStoreRoleResponse ObjectStoreRolesPatch(ctx).ObjectStoreRole(objectStoreRole).XRequestID(xRequestID).ContextNames(contextNames).Ids(ids).Names(names).Execute()

PATCH object-store-roles



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesPatch(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesPatch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesPatch`: ObjectStoreRoleResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesPatch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesPatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **objectStoreRole** | [**ObjectStoreRole**](ObjectStoreRole.md) |  | 
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 
 **ids** | **[]string** | Performs the operation on the single resource specified by ID. Only one value is supported; specifying multiple IDs in comma-separated format is not allowed. The &#x60;ids&#x60; or &#x60;names&#x60; parameter is required, but they cannot be set together.  | 
 **names** | **[]string** | Performs the operation on the single resource specified. Only one value is supported; specifying multiple values in comma-separated format is not allowed. The &#x60;ids&#x60; or &#x60;names&#x60; parameter is required, but they cannot be set together.  | 

### Return type

[**ObjectStoreRoleResponse**](ObjectStoreRoleResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ObjectStoreRolesPost

> ObjectStoreRoleResponse ObjectStoreRolesPost(ctx).Names(names).ObjectStoreRole(objectStoreRole).XRequestID(xRequestID).ContextNames(contextNames).Execute()

POST object-store-roles



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "github.com/PureStorage-OpenConnect/go-pure-client/flashblade/FB_2_31"
)

func main() {
    configuration, err := openapiclient.NewConfigurationBuilder(server.URL).
        APIToken(apiToken).
        Build()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client configuration: %v\n", err)
    }
    apiClient, err := openapiclient.NewClient(configuration)
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when creating api client: %v\n", err)
    }
    req := apiClient.ObjectStoreRolesAPI.ObjectStoreRolesPost(context.Background())
    // Set request parameters ...

    resp, r, err := req.Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ObjectStoreRolesAPI.ObjectStoreRolesPost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ObjectStoreRolesPost`: ObjectStoreRoleResponse
    fmt.Fprintf(os.Stdout, "Response from `ObjectStoreRolesAPI.ObjectStoreRolesPost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiObjectStoreRolesPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **names** | **[]string** | Performs the operation on the unique name specified. Only a single name is supported; specifying multiple names in comma-separated format is not allowed.  If there is not a resource that matches the specified name, then an error is returned, except when creating a new resource.  | 
 **objectStoreRole** | [**ObjectStoreRolePost**](ObjectStoreRolePost.md) |  | 
 **xRequestID** | **string** | Supplied by client during request or generated by server.  | 
 **contextNames** | **[]string** | Performs the operation on the context specified.  If specified, the context names must be an array of size 1, and the single element must be the name of an array in the same fleet or the name of the fleet itself. If not specified, the context will default to the array that received this request.  Other parameters provided with the request, such as names of volumes or snapshots, are resolved relative to the provided &#x60;context&#x60;.  | 

### Return type

[**ObjectStoreRoleResponse**](ObjectStoreRoleResponse.md)

### Authorization

Authorization is handled by the Authenticator specified in the configuration and data are filled automatically. Use param authorization only when you need to override this behaviour.

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

