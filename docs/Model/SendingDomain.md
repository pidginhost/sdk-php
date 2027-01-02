# SendingDomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [readonly]
**name** | **string** |  | [readonly]
**status** | [**\PidginHost\Sdk\Model\SendingDomainStatusEnum**](SendingDomainStatusEnum.md) |  | [readonly]
**dns_source** | [**\PidginHost\Sdk\Model\DnsSourceEnum**](DnsSourceEnum.md) |  | [readonly]
**use_inbound** | **bool** |  | [readonly]
**dkim_selector** | **string** |  | [readonly]
**dkim_record** | **string** | Required. TXT value for &lt;dkim_selector&gt;._domainkey.&lt;name&gt;. | [readonly]
**dkim_previous_selector** | **string** |  | [readonly]
**dkim_previous_retire_at** | **string** |  | [readonly]
**return_path_record** | **string** | Required. CNAME target for psrp.&lt;name&gt;. | [readonly]
**spf_record** | **string** | Always empty. Keep your own SPF record as it is. | [readonly]
**dmarc_record** | **string** | Optional. TXT value for _dmarc.&lt;name&gt; if neither it nor a parent domain has a DMARC policy. | [readonly]
**verified_at** | **string** |  | [readonly]
**last_check_at** | **string** |  | [readonly]
**last_check_errors** | **string[]** |  | [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
