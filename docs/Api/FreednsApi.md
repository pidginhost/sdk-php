# PidginHost\Sdk\FreednsApi



All URIs are relative to https://www.pidginhost.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**freednsDnsActivateCreate()**](FreednsApi.md#freednsDnsActivateCreate) | **POST** /api/freedns/dns/activate/ |  |
| [**freednsDnsAddDomainCreate()**](FreednsApi.md#freednsDnsAddDomainCreate) | **POST** /api/freedns/dns/add-domain/ |  |
| [**freednsDnsAddRecordCreate()**](FreednsApi.md#freednsDnsAddRecordCreate) | **POST** /api/freedns/dns/add-record/ |  |
| [**freednsDnsDeactivateCreate()**](FreednsApi.md#freednsDnsDeactivateCreate) | **POST** /api/freedns/dns/deactivate/ |  |
| [**freednsDnsDeleteRecordCreate()**](FreednsApi.md#freednsDnsDeleteRecordCreate) | **POST** /api/freedns/dns/delete-record/ |  |
| [**freednsDnsExternalDomainsList()**](FreednsApi.md#freednsDnsExternalDomainsList) | **GET** /api/freedns/dns/external-domains/ |  |
| [**freednsDnsList()**](FreednsApi.md#freednsDnsList) | **GET** /api/freedns/dns/ |  |
| [**freednsDnsRecordsList()**](FreednsApi.md#freednsDnsRecordsList) | **GET** /api/freedns/dns/records/ |  |
| [**freednsDnsRemoveDomainCreate()**](FreednsApi.md#freednsDnsRemoveDomainCreate) | **POST** /api/freedns/dns/remove-domain/ |  |


## `freednsDnsActivateCreate()`

```php
freednsDnsActivateCreate($activate_free_dns_request): \PidginHost\Sdk\Model\ActivateFreeDNSResponse
```



Activate FreeDNS for a domain. For internal domains the nameservers are changed to PidginHost NS. A default zone is created on the cPanel node.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$activate_free_dns_request = new \PidginHost\Sdk\Model\ActivateFreeDNSRequest(); // \PidginHost\Sdk\Model\ActivateFreeDNSRequest

try {
    $result = $apiInstance->freednsDnsActivateCreate($activate_free_dns_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsActivateCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **activate_free_dns_request** | [**\PidginHost\Sdk\Model\ActivateFreeDNSRequest**](../Model/ActivateFreeDNSRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\ActivateFreeDNSResponse**](../Model/ActivateFreeDNSResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsAddDomainCreate()`

```php
freednsDnsAddDomainCreate($add_external_domain_request): \PidginHost\Sdk\Model\ExternalDomain
```



Add a domain registered elsewhere. Set the returned nameservers at its registrar, or publish the TXT record first if the domain already has working DNS. We check every ten minutes and then create the zone. Repeat the call to read the same request again.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$add_external_domain_request = new \PidginHost\Sdk\Model\AddExternalDomainRequest(); // \PidginHost\Sdk\Model\AddExternalDomainRequest

try {
    $result = $apiInstance->freednsDnsAddDomainCreate($add_external_domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsAddDomainCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **add_external_domain_request** | [**\PidginHost\Sdk\Model\AddExternalDomainRequest**](../Model/AddExternalDomainRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\ExternalDomain**](../Model/ExternalDomain.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsAddRecordCreate()`

```php
freednsDnsAddRecordCreate($domain, $source, $dns_record_create_request): \PidginHost\Sdk\Model\DNSRecordMutateResponse
```



Add or edit a DNS record. To edit an existing record, include the 'line' field with its line number. Required type-specific fields depend on 'type': A/AAAA → address; CNAME → cname; MX → preference, exchange; SRV → priority, weight, port, target; TXT → txtdata, unencoded; TYPE257 (CAA) → flag, tag, value.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string | Domain name or PK.
$source = 'source_example'; // string | 'internal' or 'external'.
$dns_record_create_request = new \PidginHost\Sdk\Model\DNSRecordCreateRequest(); // \PidginHost\Sdk\Model\DNSRecordCreateRequest

try {
    $result = $apiInstance->freednsDnsAddRecordCreate($domain, $source, $dns_record_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsAddRecordCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name or PK. | |
| **source** | **string**| &#39;internal&#39; or &#39;external&#39;. | |
| **dns_record_create_request** | [**\PidginHost\Sdk\Model\DNSRecordCreateRequest**](../Model/DNSRecordCreateRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DNSRecordMutateResponse**](../Model/DNSRecordMutateResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsDeactivateCreate()`

```php
freednsDnsDeactivateCreate($deactivate_free_dns_request): \PidginHost\Sdk\Model\DeactivateFreeDNSResponse
```



Deactivate FreeDNS for a domain. The DNS zone is removed from the cPanel node and, for internal domains, the original nameservers are restored.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deactivate_free_dns_request = new \PidginHost\Sdk\Model\DeactivateFreeDNSRequest(); // \PidginHost\Sdk\Model\DeactivateFreeDNSRequest

try {
    $result = $apiInstance->freednsDnsDeactivateCreate($deactivate_free_dns_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsDeactivateCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deactivate_free_dns_request** | [**\PidginHost\Sdk\Model\DeactivateFreeDNSRequest**](../Model/DeactivateFreeDNSRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DeactivateFreeDNSResponse**](../Model/DeactivateFreeDNSResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsDeleteRecordCreate()`

```php
freednsDnsDeleteRecordCreate($domain, $source, $delete_record_request): \PidginHost\Sdk\Model\DeleteRecordResponse
```



Delete a DNS record by its line number.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string | Domain name or PK.
$source = 'source_example'; // string | 'internal' or 'external'.
$delete_record_request = new \PidginHost\Sdk\Model\DeleteRecordRequest(); // \PidginHost\Sdk\Model\DeleteRecordRequest

try {
    $result = $apiInstance->freednsDnsDeleteRecordCreate($domain, $source, $delete_record_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsDeleteRecordCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name or PK. | |
| **source** | **string**| &#39;internal&#39; or &#39;external&#39;. | |
| **delete_record_request** | [**\PidginHost\Sdk\Model\DeleteRecordRequest**](../Model/DeleteRecordRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DeleteRecordResponse**](../Model/DeleteRecordResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsExternalDomainsList()`

```php
freednsDnsExternalDomainsList(): \PidginHost\Sdk\Model\ExternalDomain[]
```



List the domains registered elsewhere that you added, with the nameservers each one needs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->freednsDnsExternalDomainsList();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsExternalDomainsList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PidginHost\Sdk\Model\ExternalDomain[]**](../Model/ExternalDomain.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsList()`

```php
freednsDnsList(): \PidginHost\Sdk\Model\FreeDNSDomain[]
```



List all domains with active FreeDNS for the authenticated user.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->freednsDnsList();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PidginHost\Sdk\Model\FreeDNSDomain[]**](../Model/FreeDNSDomain.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsRecordsList()`

```php
freednsDnsRecordsList($domain, $source): \PidginHost\Sdk\Model\DNSRecord[]
```



List all DNS records for a domain with active FreeDNS.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string | Domain name or PK.
$source = 'source_example'; // string | 'internal' or 'external'.

try {
    $result = $apiInstance->freednsDnsRecordsList($domain, $source);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsRecordsList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain name or PK. | |
| **source** | **string**| &#39;internal&#39; or &#39;external&#39;. | |

### Return type

[**\PidginHost\Sdk\Model\DNSRecord[]**](../Model/DNSRecord.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `freednsDnsRemoveDomainCreate()`

```php
freednsDnsRemoveDomainCreate($remove_external_domain_request): \PidginHost\Sdk\Model\RemoveExternalDomainResponse
```



Remove a domain you added, with its DNS zone, or cancel its request.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: tokenAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');

// Configure API key authorization: cookieAuth
$config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKey('sessionid', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = PidginHost\Sdk\Configuration::getDefaultConfiguration()->setApiKeyPrefix('sessionid', 'Bearer');


$apiInstance = new PidginHost\Sdk\Api\FreednsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$remove_external_domain_request = new \PidginHost\Sdk\Model\RemoveExternalDomainRequest(); // \PidginHost\Sdk\Model\RemoveExternalDomainRequest

try {
    $result = $apiInstance->freednsDnsRemoveDomainCreate($remove_external_domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FreednsApi->freednsDnsRemoveDomainCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **remove_external_domain_request** | [**\PidginHost\Sdk\Model\RemoveExternalDomainRequest**](../Model/RemoveExternalDomainRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\RemoveExternalDomainResponse**](../Model/RemoveExternalDomainResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
