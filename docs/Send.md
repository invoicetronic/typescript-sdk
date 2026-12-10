# Send

A sent invoice.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Unique identifier. For POST requests, leave it at &#x60;0&#x60; — the server will assign one automatically. For PUT requests, set it to the id of the record you want to update. | [optional] [default to undefined]
**created** | **string** | Creation date. It is set automatically. | [optional] [readonly] [default to undefined]
**version** | **number** | Row version, for optimistic concurrency. It is set automatically. | [optional] [readonly] [default to undefined]
**user_id** | **number** | User id. It is set automatically based on the authenticated user. | [optional] [readonly] [default to undefined]
**company_id** | **number** | Company id. It is set automatically based on the VAT number extracted from the invoice payload (the sender for &#x60;send&#x60;, the recipient for &#x60;receive&#x60;). | [optional] [readonly] [default to undefined]
**committente** | **string** | VAT number of the Cessionario/Committente (customer). This is automatically set based on the recipient\&#39;s VAT number. | [optional] [readonly] [default to undefined]
**prestatore** | **string** | VAT number of the Cedente/Prestatore (vendor). This is automatically set based on the sender\&#39;s VAT number. | [optional] [readonly] [default to undefined]
**identifier** | **string** | SDI identifier. This is set by the SDI and is guaranteed to be unique within the SDI system. | [optional] [readonly] [default to undefined]
**file_name** | **string** | Xml file name. If not provided on send, it will be auto-generated. | [optional] [default to undefined]
**format** | **string** | SDI format (FPA12, FPR12, FSM10, ...) | [optional] [default to undefined]
**payload** | **string** | Invoice file content, as plain XML text or Base64 of the original file bytes, as described by &#x60;encoding&#x60;. On send, it can be Base64 encoded or plain XML. Received signed files (.p7m) and XML files in an encoding other than UTF-8 are returned in Base64. It is guaranteed to be encrypted at rest. | [default to undefined]
**last_update** | **string** | Last update from SDI. | [optional] [readonly] [default to undefined]
**date_sent** | **string** | When the invoice was sent to SDI. | [optional] [readonly] [default to undefined]
**documents** | [**Array&lt;DocumentData&gt;**](DocumentData.md) | The invoices included in the payload. This is set by the system, based on the xml content. | [optional] [readonly] [default to undefined]
**encoding** | **string** | Whether the payload is Base64 encoded or a plain XML (text). | [optional] [default to undefined]
**nome_committente** | **string** | Business name of the committente (client/buyer) extracted from the invoice XML. | [optional] [readonly] [default to undefined]
**meta_data** | **{ [key: string]: string; }** | Optional metadata, as json. | [optional] [default to undefined]
**latest_state** | **string** | Current SDI state of the invoice. Reflects the most recent update received from SDI. Null when no update has been received yet. | [optional] [readonly] [default to undefined]
**company** | [**Company**](Company.md) |  | [optional] [default to undefined]

## Example

```typescript
import { Send } from '@invoicetronic/ts-sdk';

const instance: Send = {
    id,
    created,
    version,
    user_id,
    company_id,
    committente,
    prestatore,
    identifier,
    file_name,
    format,
    payload,
    last_update,
    date_sent,
    documents,
    encoding,
    nome_committente,
    meta_data,
    latest_state,
    company,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
