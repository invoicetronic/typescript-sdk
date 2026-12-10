# UpdateApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**updateGet**](#updateget) | **GET** /update | List updates|
|[**updateIdGet**](#updateidget) | **GET** /update/{id} | Get an update by id|
|[**updateIdNotificationGet**](#updateidnotificationget) | **GET** /update/{id}/notification | Get the original SDI notification file of an update|

# **updateGet**
> Array<Update> updateGet()

Retrieve a paginated list of updates. Results can be filtered by various criteria such as company, send item, SDI state, and date ranges.  **Updates** are status notifications from Italy\'s SDI (Sistema di Interscambio) about invoices you sent. Multiple updates can exist for the same send item as the invoice progresses through the SDI workflow.  The `state` field is the most important property and can have the following values:  | Value | Name | Description | |-------|------|-------------| | 2 | `Inviato` | Sent to the SDI. | | 5 | `Consegnato` | Delivered to the recipient. | | 6 | `NonConsegnato` | Not delivered to the recipient. Only relevant for public administration entities. | | 7 | `Scartato` | Rejected by the SDI. | | 8 | `AccettatoDalDestinatario` | Accepted by the recipient. Only relevant for public administration entities. | | 9 | `RifiutatoDalDestinatario` | Rejected by the recipient. Only relevant for public administration entities. | | 10 | `ImpossibilitaDiRecapito` | It was not possible to deliver the document to the recipient\'s reception system. For private recipients, it is available on the recipient\'s tax drawer. For public administration entities, the SDI has issued the attestation of transmission with impossibility of delivery (AT): you can deliver the invoice to the entity directly. This case is extremely rare. | | 11 | `DecorrenzaTermini` | A public administration entity has not responded for more than 15 days. The document is considered delivered. | | 12 | `AttestazioneTrasmissioneFattura` | Not used. The attestation of transmission with impossibility of delivery (AT) is reported as `ImpossibilitaDiRecapito`. |  **Cost:** Querying this endpoint is free and does not count as an operation against your plan limits.  **Important:** Always monitor the state of your sent invoices. A state of `Inviato` only means the invoice has been submitted to SDI, not that it has been delivered. A state like `Scartato` indicates that the invoice was **not** successfully delivered and may require corrective action, such as fixing validation errors and resubmitting. In that case, `description` contains the reason for the rejection.

### Example

```typescript
import {
    UpdateApi,
    Configuration
} from '@invoicetronic/ts-sdk';

const configuration = new Configuration();
const apiInstance = new UpdateApi(configuration);

let companyId: number; //Company id (optional) (default to undefined)
let identifier: string; //SDI identifier. (optional) (default to undefined)
let prestatore: string; //Vat number or fiscal code. (optional) (default to undefined)
let unread: boolean; //Unread items only. (optional) (default to undefined)
let sendId: number; //Send item\'s id. (optional) (default to undefined)
let state: 'Inviato' | 'Consegnato' | 'NonConsegnato' | 'Scartato' | 'AccettatoDalDestinatario' | 'RifiutatoDalDestinatario' | 'ImpossibilitaDiRecapito' | 'DecorrenzaTermini' | 'AttestazioneTrasmissioneFattura'; //SDI state (optional) (default to undefined)
let lastUpdateFrom: string; //UTC ISO 8601 (2024-11-29T12:34:56Z) (optional) (default to undefined)
let lastUpdateTo: string; //UTC ISO 8601 (2024-11-29T12:34:56Z) (optional) (default to undefined)
let dateSentFrom: string; //UTC ISO 8601 (2024-11-29T12:34:56Z) (optional) (default to undefined)
let dateSentTo: string; //UTC ISO 8601 (2024-11-29T12:34:56Z) (optional) (default to undefined)
let page: number; //Page number. (optional) (default to 1)
let pageSize: number; //Items per page. Cannot be greater than 200. (optional) (default to 100)
let sort: string; //Sort by field. Prefix with \'-\' for descending order. (optional) (default to 'last_update')

const { status, data } = await apiInstance.updateGet(
    companyId,
    identifier,
    prestatore,
    unread,
    sendId,
    state,
    lastUpdateFrom,
    lastUpdateTo,
    dateSentFrom,
    dateSentTo,
    page,
    pageSize,
    sort
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **companyId** | [**number**] | Company id | (optional) defaults to undefined|
| **identifier** | [**string**] | SDI identifier. | (optional) defaults to undefined|
| **prestatore** | [**string**] | Vat number or fiscal code. | (optional) defaults to undefined|
| **unread** | [**boolean**] | Unread items only. | (optional) defaults to undefined|
| **sendId** | [**number**] | Send item\&#39;s id. | (optional) defaults to undefined|
| **state** | [**&#39;Inviato&#39; | &#39;Consegnato&#39; | &#39;NonConsegnato&#39; | &#39;Scartato&#39; | &#39;AccettatoDalDestinatario&#39; | &#39;RifiutatoDalDestinatario&#39; | &#39;ImpossibilitaDiRecapito&#39; | &#39;DecorrenzaTermini&#39; | &#39;AttestazioneTrasmissioneFattura&#39;**]**Array<&#39;Inviato&#39; &#124; &#39;Consegnato&#39; &#124; &#39;NonConsegnato&#39; &#124; &#39;Scartato&#39; &#124; &#39;AccettatoDalDestinatario&#39; &#124; &#39;RifiutatoDalDestinatario&#39; &#124; &#39;ImpossibilitaDiRecapito&#39; &#124; &#39;DecorrenzaTermini&#39; &#124; &#39;AttestazioneTrasmissioneFattura&#39;>** | SDI state | (optional) defaults to undefined|
| **lastUpdateFrom** | [**string**] | UTC ISO 8601 (2024-11-29T12:34:56Z) | (optional) defaults to undefined|
| **lastUpdateTo** | [**string**] | UTC ISO 8601 (2024-11-29T12:34:56Z) | (optional) defaults to undefined|
| **dateSentFrom** | [**string**] | UTC ISO 8601 (2024-11-29T12:34:56Z) | (optional) defaults to undefined|
| **dateSentTo** | [**string**] | UTC ISO 8601 (2024-11-29T12:34:56Z) | (optional) defaults to undefined|
| **page** | [**number**] | Page number. | (optional) defaults to 1|
| **pageSize** | [**number**] | Items per page. Cannot be greater than 200. | (optional) defaults to 100|
| **sort** | [**string**] | Sort by field. Prefix with \&#39;-\&#39; for descending order. | (optional) defaults to 'last_update'|


### Return type

**Array<Update>**

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  -  |
|**400** | Bad Request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateIdGet**
> Update updateIdGet()

Retrieve an update by its internal id.  **Updates** are status notifications from Italy\'s SDI (Sistema di Interscambio) about invoices you sent. Multiple updates can exist for the same send item as the invoice progresses through the SDI workflow.  The `state` field is the most important property and can have the following values:  | Value | Name | Description | |-------|------|-------------| | 2 | `Inviato` | Sent to the SDI. | | 5 | `Consegnato` | Delivered to the recipient. | | 6 | `NonConsegnato` | Not delivered to the recipient. Only relevant for public administration entities. | | 7 | `Scartato` | Rejected by the SDI. | | 8 | `AccettatoDalDestinatario` | Accepted by the recipient. Only relevant for public administration entities. | | 9 | `RifiutatoDalDestinatario` | Rejected by the recipient. Only relevant for public administration entities. | | 10 | `ImpossibilitaDiRecapito` | It was not possible to deliver the document to the recipient\'s reception system. For private recipients, it is available on the recipient\'s tax drawer. For public administration entities, the SDI has issued the attestation of transmission with impossibility of delivery (AT): you can deliver the invoice to the entity directly. This case is extremely rare. | | 11 | `DecorrenzaTermini` | A public administration entity has not responded for more than 15 days. The document is considered delivered. | | 12 | `AttestazioneTrasmissioneFattura` | Not used. The attestation of transmission with impossibility of delivery (AT) is reported as `ImpossibilitaDiRecapito`. |  **Cost:** Querying this endpoint is free and does not count as an operation against your plan limits.  **Important:** Always monitor the state of your sent invoices. A state of `Inviato` only means the invoice has been submitted to SDI, not that it has been delivered. A state like `Scartato` indicates that the invoice was **not** successfully delivered and may require corrective action, such as fixing validation errors and resubmitting. In that case, `description` contains the reason for the rejection.

### Example

```typescript
import {
    UpdateApi,
    Configuration
} from '@invoicetronic/ts-sdk';

const configuration = new Configuration();
const apiInstance = new UpdateApi(configuration);

let id: number; //Item id (default to undefined)

const { status, data } = await apiInstance.updateIdGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] | Item id | defaults to undefined|


### Return type

**Update**

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateIdNotificationGet**
> File updateIdNotificationGet()

Download the original file of the SDI notification behind an update, byte for byte as the SDI issued it, signed. Useful to archive the receipts alongside the invoices: the update itself only carries the data extracted from the file (`state`, `description`, `message_id`, `errors`).  ### Response  - **RC, NS, MC, NE, DT** notifications: `application/xml`, the signed XML file. - **AT** attestation (transmission with impossibility of delivery, state `ImpossibilitaDiRecapito` for a public   administration recipient): `application/zip`, the zip issued by the SDI with the invoice and the signed   attestation. Deliver it to the public administration as it is.  The SDI file name (e.g. `IT01234567890_00001_RC_001.xml`, or `.zip` for the AT) is in the `Content-Disposition` header.  ### When the file is not available  The response is `404` with `code` set to `notification_not_available` when the update has no file:  - updates in the `Inviato` state, which does not come from an SDI notification; - updates received before this endpoint was released.  A plain `404` without `code` means that the update does not exist or is not visible to your API key.  In the Sandbox the files are generated by the simulator with the same structure as the real ones, but they are not signed.  ### Billing  The first successful download of each file counts as one operation; downloading the same file again is free. A `404` is never charged, and the Sandbox is free as usual. When the operations are used up the endpoint answers `403`, also for files already downloaded. Downloading the file does not mark the update as read (`is_read`). 

### Example

```typescript
import {
    UpdateApi,
    Configuration
} from '@invoicetronic/ts-sdk';

const configuration = new Configuration();
const apiInstance = new UpdateApi(configuration);

let id: number; //Item id (default to undefined)

const { status, data } = await apiInstance.updateIdNotificationGet(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**number**] | Item id | defaults to undefined|


### Return type

**File**

### Authorization

[Basic](../README.md#Basic)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml, application/zip, application/problem+json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OK |  -  |
|**403** | Forbidden |  -  |
|**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

