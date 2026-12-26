# HTTPRoute

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [readonly]
**name** | **string** |  |
**namespace** | **string** |  | [optional]
**hostnames** | **string[]** | List of hostnames to route (e.g., [\&quot;example.com\&quot;, \&quot;www.example.com\&quot;]) |
**backend_service_name** | **string** | Name of the backend Kubernetes Service |
**backend_service_port** | **int** | Port of the backend Service |
**backend_namespace** | **string** | Namespace of the backend Service | [optional] [default to 'default']
**path_prefix** | **string** | Path prefix to match (default: /) | [optional] [default to '/']
**enable_tls** | **bool** | Attach the route to the Gateway listener named https. New clusters do not have one: add it with your own certificate first, as the cluster documentation shows. | [optional]
**status_ready** | **bool** |  | [readonly]
**status_message** | **string** |  | [readonly]
**created** | **string** |  | [readonly]
**updated** | **string** |  | [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
