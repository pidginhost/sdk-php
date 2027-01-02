# EmailSendResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **string** | Id of the message to the first recipient. |
**queued_at** | **string** |  |
**status** | [**\PidginHost\Sdk\Model\EmailSendResponseStatusEnum**](EmailSendResponseStatusEnum.md) | Partial means that some recipients were refused. See messages.  * &#x60;queued&#x60; - queued * &#x60;partial&#x60; - partial |
**messages** | [**\PidginHost\Sdk\Model\SentMessage[]**](SentMessage.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
