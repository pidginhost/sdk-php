# PidginHost\Sdk\DomainApi



All URIs are relative to https://www.pidginhost.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**domainDomainCancelCreate()**](DomainApi.md#domainDomainCancelCreate) | **POST** /api/domain/domain/{domain}/cancel/ |  |
| [**domainDomainCheckAvailabilityCreate()**](DomainApi.md#domainDomainCheckAvailabilityCreate) | **POST** /api/domain/domain/check-availability/ |  |
| [**domainDomainCheckAvailabilityRetrieve()**](DomainApi.md#domainDomainCheckAvailabilityRetrieve) | **GET** /api/domain/domain/check-availability/ |  |
| [**domainDomainContactsCreate()**](DomainApi.md#domainDomainContactsCreate) | **POST** /api/domain/domain/{domain}/contacts/ |  |
| [**domainDomainCreate()**](DomainApi.md#domainDomainCreate) | **POST** /api/domain/domain/ |  |
| [**domainDomainDnsCreate()**](DomainApi.md#domainDomainDnsCreate) | **POST** /api/domain/domain/{domain}/dns/ |  |
| [**domainDomainDnsDestroy()**](DomainApi.md#domainDomainDnsDestroy) | **DELETE** /api/domain/domain/{domain}/dns/{name}/ |  |
| [**domainDomainDnsList()**](DomainApi.md#domainDomainDnsList) | **GET** /api/domain/domain/{domain}/dns/ |  |
| [**domainDomainList()**](DomainApi.md#domainDomainList) | **GET** /api/domain/domain/ |  |
| [**domainDomainNameserversCreate()**](DomainApi.md#domainDomainNameserversCreate) | **POST** /api/domain/domain/{domain}/nameservers/ |  |
| [**domainDomainPartialUpdate()**](DomainApi.md#domainDomainPartialUpdate) | **PATCH** /api/domain/domain/{domain}/ |  |
| [**domainDomainRenewCreate()**](DomainApi.md#domainDomainRenewCreate) | **POST** /api/domain/domain/{domain}/renew/ |  |
| [**domainDomainRetrieve()**](DomainApi.md#domainDomainRetrieve) | **GET** /api/domain/domain/{domain}/ |  |
| [**domainDomainTransferRoDomainCreate()**](DomainApi.md#domainDomainTransferRoDomainCreate) | **POST** /api/domain/domain/transfer-ro-domain/ |  |
| [**domainDomainUpdate()**](DomainApi.md#domainDomainUpdate) | **PUT** /api/domain/domain/{domain}/ |  |
| [**domainRegistrantsCreate()**](DomainApi.md#domainRegistrantsCreate) | **POST** /api/domain/registrants/ |  |
| [**domainRegistrantsDestroy()**](DomainApi.md#domainRegistrantsDestroy) | **DELETE** /api/domain/registrants/{id}/ |  |
| [**domainRegistrantsList()**](DomainApi.md#domainRegistrantsList) | **GET** /api/domain/registrants/ |  |
| [**domainRegistrantsPartialUpdate()**](DomainApi.md#domainRegistrantsPartialUpdate) | **PATCH** /api/domain/registrants/{id}/ |  |
| [**domainRegistrantsRetrieve()**](DomainApi.md#domainRegistrantsRetrieve) | **GET** /api/domain/registrants/{id}/ |  |
| [**domainRegistrantsUpdate()**](DomainApi.md#domainRegistrantsUpdate) | **PUT** /api/domain/registrants/{id}/ |  |
| [**domainTldCatalogRetrieve()**](DomainApi.md#domainTldCatalogRetrieve) | **GET** /api/domain/tld/catalog/ |  |
| [**domainTldList()**](DomainApi.md#domainTldList) | **GET** /api/domain/tld/ |  |
| [**domainTldRetrieve()**](DomainApi.md#domainTldRetrieve) | **GET** /api/domain/tld/{id}/ |  |


## `domainDomainCancelCreate()`

```php
domainDomainCancelCreate($domain): \PidginHost\Sdk\Model\DomainCancelResponse
```



Cancel the service associated with this domain.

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string

try {
    $result = $apiInstance->domainDomainCancelCreate($domain);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainCancelCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |

### Return type

[**\PidginHost\Sdk\Model\DomainCancelResponse**](../Model/DomainCancelResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainCheckAvailabilityCreate()`

```php
domainDomainCheckAvailabilityCreate($check_availability_request): \PidginHost\Sdk\Model\DomainAvailability
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$check_availability_request = new \PidginHost\Sdk\Model\CheckAvailabilityRequest(); // \PidginHost\Sdk\Model\CheckAvailabilityRequest

try {
    $result = $apiInstance->domainDomainCheckAvailabilityCreate($check_availability_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainCheckAvailabilityCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **check_availability_request** | [**\PidginHost\Sdk\Model\CheckAvailabilityRequest**](../Model/CheckAvailabilityRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DomainAvailability**](../Model/DomainAvailability.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainCheckAvailabilityRetrieve()`

```php
domainDomainCheckAvailabilityRetrieve($domain): \PidginHost\Sdk\Model\DomainAvailability
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string | Domain with tld, ex: example.com

try {
    $result = $apiInstance->domainDomainCheckAvailabilityRetrieve($domain);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainCheckAvailabilityRetrieve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**| Domain with tld, ex: example.com | |

### Return type

[**\PidginHost\Sdk\Model\DomainAvailability**](../Model/DomainAvailability.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainContactsCreate()`

```php
domainDomainContactsCreate($domain, $contacts_update_request): \PidginHost\Sdk\Model\ContactsUpdateResponse
```



Update a contact from a saved registrant. The current address must confirm email changes.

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$contacts_update_request = new \PidginHost\Sdk\Model\ContactsUpdateRequest(); // \PidginHost\Sdk\Model\ContactsUpdateRequest

try {
    $result = $apiInstance->domainDomainContactsCreate($domain, $contacts_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainContactsCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **contacts_update_request** | [**\PidginHost\Sdk\Model\ContactsUpdateRequest**](../Model/ContactsUpdateRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\ContactsUpdateResponse**](../Model/ContactsUpdateResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainCreate()`

```php
domainDomainCreate($domain_create_request): \PidginHost\Sdk\Model\DomainCreate
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_create_request = new \PidginHost\Sdk\Model\DomainCreateRequest(); // \PidginHost\Sdk\Model\DomainCreateRequest

try {
    $result = $apiInstance->domainDomainCreate($domain_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_create_request** | [**\PidginHost\Sdk\Model\DomainCreateRequest**](../Model/DomainCreateRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DomainCreate**](../Model/DomainCreate.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainDnsCreate()`

```php
domainDomainDnsCreate($domain, $dns_glue_request): \PidginHost\Sdk\Model\DNSGlue
```



List or upsert glue / personal-DNS records (child nameserver hosts) for this domain. POST body: ``{\"name\": \"ns1\", \"ip\": \"1.2.3.4\", \"ip2\": \"\"}``.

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$dns_glue_request = new \PidginHost\Sdk\Model\DNSGlueRequest(); // \PidginHost\Sdk\Model\DNSGlueRequest

try {
    $result = $apiInstance->domainDomainDnsCreate($domain, $dns_glue_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainDnsCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **dns_glue_request** | [**\PidginHost\Sdk\Model\DNSGlueRequest**](../Model/DNSGlueRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DNSGlue**](../Model/DNSGlue.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainDnsDestroy()`

```php
domainDomainDnsDestroy($domain, $name)
```



Delete a glue / personal-DNS record (and deregister the nameserver host at the registrar).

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$name = 'name_example'; // string

try {
    $apiInstance->domainDomainDnsDestroy($domain, $name);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainDnsDestroy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **name** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainDnsList()`

```php
domainDomainDnsList($domain, $page): \PidginHost\Sdk\Model\PaginatedDNSGlueList
```



List or upsert glue / personal-DNS records (child nameserver hosts) for this domain. POST body: ``{\"name\": \"ns1\", \"ip\": \"1.2.3.4\", \"ip2\": \"\"}``.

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$page = 56; // int | A page number within the paginated result set.

try {
    $result = $apiInstance->domainDomainDnsList($domain, $page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainDnsList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **page** | **int**| A page number within the paginated result set. | [optional] |

### Return type

[**\PidginHost\Sdk\Model\PaginatedDNSGlueList**](../Model/PaginatedDNSGlueList.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainList()`

```php
domainDomainList($page, $status_group): \PidginHost\Sdk\Model\PaginatedDomainList
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 56; // int | A page number within the paginated result set.
$status_group = 'status_group_example'; // string | Filter by the account service status before pagination; ordered by expiry, then ID.

try {
    $result = $apiInstance->domainDomainList($page, $status_group);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| A page number within the paginated result set. | [optional] |
| **status_group** | **string**| Filter by the account service status before pagination; ordered by expiry, then ID. | [optional] |

### Return type

[**\PidginHost\Sdk\Model\PaginatedDomainList**](../Model/PaginatedDomainList.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainNameserversCreate()`

```php
domainDomainNameserversCreate($domain, $nameservers_update_request): \PidginHost\Sdk\Model\NameserversUpdateResponse
```



Update nameservers for this domain.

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$nameservers_update_request = new \PidginHost\Sdk\Model\NameserversUpdateRequest(); // \PidginHost\Sdk\Model\NameserversUpdateRequest

try {
    $result = $apiInstance->domainDomainNameserversCreate($domain, $nameservers_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainNameserversCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **nameservers_update_request** | [**\PidginHost\Sdk\Model\NameserversUpdateRequest**](../Model/NameserversUpdateRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\NameserversUpdateResponse**](../Model/NameserversUpdateResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainPartialUpdate()`

```php
domainDomainPartialUpdate($domain, $patched_domain_request): \PidginHost\Sdk\Model\Domain
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$patched_domain_request = new \PidginHost\Sdk\Model\PatchedDomainRequest(); // \PidginHost\Sdk\Model\PatchedDomainRequest

try {
    $result = $apiInstance->domainDomainPartialUpdate($domain, $patched_domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainPartialUpdate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **patched_domain_request** | [**\PidginHost\Sdk\Model\PatchedDomainRequest**](../Model/PatchedDomainRequest.md)|  | [optional] |

### Return type

[**\PidginHost\Sdk\Model\Domain**](../Model/Domain.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainRenewCreate()`

```php
domainDomainRenewCreate($domain, $renew_domain_request): \PidginHost\Sdk\Model\RenewDomainResponse
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$renew_domain_request = new \PidginHost\Sdk\Model\RenewDomainRequest(); // \PidginHost\Sdk\Model\RenewDomainRequest

try {
    $result = $apiInstance->domainDomainRenewCreate($domain, $renew_domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainRenewCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **renew_domain_request** | [**\PidginHost\Sdk\Model\RenewDomainRequest**](../Model/RenewDomainRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\RenewDomainResponse**](../Model/RenewDomainResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainRetrieve()`

```php
domainDomainRetrieve($domain): \PidginHost\Sdk\Model\Domain
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string

try {
    $result = $apiInstance->domainDomainRetrieve($domain);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainRetrieve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |

### Return type

[**\PidginHost\Sdk\Model\Domain**](../Model/Domain.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainTransferRoDomainCreate()`

```php
domainDomainTransferRoDomainCreate($transfer_ro_domain_request): \PidginHost\Sdk\Model\TransferRoDomainResponse
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$transfer_ro_domain_request = new \PidginHost\Sdk\Model\TransferRoDomainRequest(); // \PidginHost\Sdk\Model\TransferRoDomainRequest

try {
    $result = $apiInstance->domainDomainTransferRoDomainCreate($transfer_ro_domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainTransferRoDomainCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **transfer_ro_domain_request** | [**\PidginHost\Sdk\Model\TransferRoDomainRequest**](../Model/TransferRoDomainRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\TransferRoDomainResponse**](../Model/TransferRoDomainResponse.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainDomainUpdate()`

```php
domainDomainUpdate($domain, $domain_request): \PidginHost\Sdk\Model\Domain
```



Manage your domains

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain = 'domain_example'; // string
$domain_request = new \PidginHost\Sdk\Model\DomainRequest(); // \PidginHost\Sdk\Model\DomainRequest

try {
    $result = $apiInstance->domainDomainUpdate($domain, $domain_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainDomainUpdate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain** | **string**|  | |
| **domain_request** | [**\PidginHost\Sdk\Model\DomainRequest**](../Model/DomainRequest.md)|  | [optional] |

### Return type

[**\PidginHost\Sdk\Model\Domain**](../Model/Domain.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainRegistrantsCreate()`

```php
domainRegistrantsCreate($domain_registrant_request): \PidginHost\Sdk\Model\DomainRegistrant
```



Manage your domain registrant views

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_registrant_request = new \PidginHost\Sdk\Model\DomainRegistrantRequest(); // \PidginHost\Sdk\Model\DomainRegistrantRequest

try {
    $result = $apiInstance->domainRegistrantsCreate($domain_registrant_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainRegistrantsCreate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_registrant_request** | [**\PidginHost\Sdk\Model\DomainRegistrantRequest**](../Model/DomainRegistrantRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DomainRegistrant**](../Model/DomainRegistrant.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainRegistrantsDestroy()`

```php
domainRegistrantsDestroy($id)
```



Manage your domain registrant views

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $apiInstance->domainRegistrantsDestroy($id);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainRegistrantsDestroy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainRegistrantsList()`

```php
domainRegistrantsList($page): \PidginHost\Sdk\Model\PaginatedDomainRegistrantList
```



Manage your domain registrant views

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 56; // int | A page number within the paginated result set.

try {
    $result = $apiInstance->domainRegistrantsList($page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainRegistrantsList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| A page number within the paginated result set. | [optional] |

### Return type

[**\PidginHost\Sdk\Model\PaginatedDomainRegistrantList**](../Model/PaginatedDomainRegistrantList.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainRegistrantsPartialUpdate()`

```php
domainRegistrantsPartialUpdate($id, $patched_domain_registrant_request): \PidginHost\Sdk\Model\DomainRegistrant
```



Manage your domain registrant views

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$patched_domain_registrant_request = new \PidginHost\Sdk\Model\PatchedDomainRegistrantRequest(); // \PidginHost\Sdk\Model\PatchedDomainRegistrantRequest

try {
    $result = $apiInstance->domainRegistrantsPartialUpdate($id, $patched_domain_registrant_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainRegistrantsPartialUpdate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **patched_domain_registrant_request** | [**\PidginHost\Sdk\Model\PatchedDomainRegistrantRequest**](../Model/PatchedDomainRegistrantRequest.md)|  | [optional] |

### Return type

[**\PidginHost\Sdk\Model\DomainRegistrant**](../Model/DomainRegistrant.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainRegistrantsRetrieve()`

```php
domainRegistrantsRetrieve($id): \PidginHost\Sdk\Model\DomainRegistrant
```



Manage your domain registrant views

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->domainRegistrantsRetrieve($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainRegistrantsRetrieve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\PidginHost\Sdk\Model\DomainRegistrant**](../Model/DomainRegistrant.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainRegistrantsUpdate()`

```php
domainRegistrantsUpdate($id, $domain_registrant_request): \PidginHost\Sdk\Model\DomainRegistrant
```



Manage your domain registrant views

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$domain_registrant_request = new \PidginHost\Sdk\Model\DomainRegistrantRequest(); // \PidginHost\Sdk\Model\DomainRegistrantRequest

try {
    $result = $apiInstance->domainRegistrantsUpdate($id, $domain_registrant_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainRegistrantsUpdate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **domain_registrant_request** | [**\PidginHost\Sdk\Model\DomainRegistrantRequest**](../Model/DomainRegistrantRequest.md)|  | |

### Return type

[**\PidginHost\Sdk\Model\DomainRegistrant**](../Model/DomainRegistrant.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainTldCatalogRetrieve()`

```php
domainTldCatalogRetrieve(): \PidginHost\Sdk\Model\TLDCatalog
```



Registration catalog uses exactly the registrar/prices used by create.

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->domainTldCatalogRetrieve();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainTldCatalogRetrieve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PidginHost\Sdk\Model\TLDCatalog**](../Model/TLDCatalog.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainTldList()`

```php
domainTldList($page): \PidginHost\Sdk\Model\PaginatedTLDList
```



Manage your TLDs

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 56; // int | A page number within the paginated result set.

try {
    $result = $apiInstance->domainTldList($page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainTldList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| A page number within the paginated result set. | [optional] |

### Return type

[**\PidginHost\Sdk\Model\PaginatedTLDList**](../Model/PaginatedTLDList.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `domainTldRetrieve()`

```php
domainTldRetrieve($id): \PidginHost\Sdk\Model\TLD
```



Manage your TLDs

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


$apiInstance = new PidginHost\Sdk\Api\DomainApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int | A unique integer value identifying this top level domain.

try {
    $result = $apiInstance->domainTldRetrieve($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DomainApi->domainTldRetrieve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**| A unique integer value identifying this top level domain. | |

### Return type

[**\PidginHost\Sdk\Model\TLD**](../Model/TLD.md)

### Authorization

[tokenAuth](../../README.md#tokenAuth), [cookieAuth](../../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
