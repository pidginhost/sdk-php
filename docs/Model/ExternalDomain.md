# ExternalDomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [readonly]
**status** | [**\PidginHost\Sdk\Model\ExternalDomainStatusEnum**](ExternalDomainStatusEnum.md) |  | [readonly]
**nameservers** | **string[]** | Set exactly these at the domain&#39;s registrar. | [readonly]
**txt_name** | **string** | Name of the TXT record that also proves control. | [readonly]
**txt_value** | **string** | Value of that TXT record. | [readonly]
**ends_at** | **string** | When the domain is dropped if nothing changes. Null when it is in use. | [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
