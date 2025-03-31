# remundo

## EOR Engagement via API

_Early access for Upwork_

# 1. Version history

| Version | Date       | Author              | Description           |
|---------|------------|---------------------|-----------------------|
| 0.1     | 25/03/2025 | Riccardo Di-Nuzzo   | Initial Draft         |
| 0.2     | 26/03/2025 | Remundo Devs        | Draft V2              |
| 0.3     | 27/03/2025 | D Revere            | Converted to Markdown |
| 0.4 | 31/03/2025 | D Revere | Migrated to GitHub |
 
# Table of contents

- [remundo](#remundo)
  - [EOR Engagement via API](#eor-engagement-via-api)
- [1. Version history](#1-version-history)
- [Table of contents](#table-of-contents)
- [3. Preamble](#3-preamble)
- [4. Commands and live updates](#4-commands-and-live-updates)
  - [4.1. JSON example](#41-json-example)
- [5. Worker engagement process flow](#5-worker-engagement-process-flow)
- [6. Getting started](#6-getting-started)
  - [6.1. Obtaining an API key](#61-obtaining-an-api-key)
  - [6.2. Accessing the Admin UI](#62-accessing-the-admin-ui)
  - [6.3. Viewing the API keys](#63-viewing-the-api-keys)
  - [6.4. Authentication](#64-authentication)
  - [6.5. Subscribe to Remundo updates](#65-subscribe-to-remundo-updates)
- [7. Organization](#7-organization)
- [8. Work order](#8-work-order)
- [9. Signing links](#9-signing-links)
  - [9.1. Direct](#91-direct)
  - [9.2. Embedded](#92-embedded)
- [10. Submit employee](#10-submit-employee)
  - [10.1. Credentials required](#101-credentials-required)
  - [10.2. Required inputs](#102-required-inputs)
  - [10.3. Payload](#103-payload)
  - [10.4. Response](#104-response)
  - [10.5. Live updates](#105-live-updates)
- [11. Get all organizations](#11-get-all-organizations)
    - [Response](#response)
- [12. Get organization by ID](#12-get-organization-by-id)
    - [Response](#response-1)
- [13. Get work order by ID](#13-get-work-order-by-id)
    - [Response](#response-2)
- [14. Get work order signing link](#14-get-work-order-signing-link)
    - [Response](#response-3)
- [15. Get agreement signing link](#15-get-agreement-signing-link)
    - [Response](#response-4)
- [16. Get candidate invite link](#16-get-candidate-invite-link)
- [17. Get work order status](#17-get-work-order-status)
    - [Response](#response-5)
- [18. Statuses and events](#18-statuses-and-events)
- [19. Support](#19-support)
- [20. Common issues](#20-common-issues)
  - [20.1. Unable to access Remundo Admin UI](#201-unable-to-access-remundo-admin-ui)
  - [20.2. Why can't I see the API reference in the Remundo Admin UI](#202-why-cant-i-see-the-api-reference-in-the-remundo-admin-ui)
  - [20.3. Why does every request return 401](#203-why-does-every-request-return-401)

# 3. Preamble

This guide was prepared for Upwork to explain the flow of creating EOR engagements using the Remundo API. This document is limited in scope and does not constitute a comprehensive reference of the API which will be provided separately. This document will cover the steps needed to create EOR work orders and the registration to Remundo platform events.

Please contact support if you have questions regarding additional API commands which are not covered in this guide.

# 4. Commands and live updates

Operations are modelled with the same base Json Schema. The commands are processed asynchronously, and processing statuses are returned in real time with live updates. It is possible for a client application to subscribe and receive the updates of a specific worker or all workers.

Following is an example of an operation:

## 4.1. JSON example

```json
{
  "Type": "SubmitEmployee",
  "Source": "contracting",
  "Id": "d05edfa0-1762-4f40-b29a-08ba139829a1",
  "Time": "2025-03-25T13:27:04Z",
  "DataContentType": "application/json",
  "DataSchema": "submit-employee/1.0",
  "Data": {
    "EmployeeDetails": {
      "FirstName": "Joe",
      "LastName": "Bloggs",
      "Email": "joebloggs@test.com"
    }
  }
}
```

1.  `Type`: this is a string indicating the specific command

2.  `Source`: this is a string indicating the processing channel. This
    information will help our system to route the specific command to
    the component responsible for processing the message

3.  `Id`: this is a string indicating a unique id for the specific command
    message

4.  `Time`: this is a date time iso format indicating the time of the
    operation

5.  `DataContentType`: this is always `application/json`

6.  `DataSchema`: this URI contains a pointer to the json schema
    validating the Data/Payload

7.  `Data`: This is a JSON Object that represents the specific payload for
    the specific command purpose. It is based on the json schema
    specified in the DataSchema field

When the command is processed, one or more events will be published. For
example, following SubmitEmployee there will be a
EmployeeEngagementStarted and so on.

If you would like to subscribe to live updates, please see the
[Subscribe To Remundo Events](#subscribe-to-remundo-updates) section.

# 5. Worker engagement process flow

Here are the required steps for setting up a worker engagement on Remundo.

1.  Ensure that you have the required API credentials and API Key.

2.  Register to live updates from Remundo.

3.  Get the Organization ID of the company for the worker.

4.  Create a Contract ID. This is the identifier for the work order.

5.  Submit the worker and engagement details.

6.  Get the Work Order document link for electronic signature by the
    client.

7.  Get the Employment Agreement link for electronic signature by the
    worker.

8.  Get the worker platform invitation link for completing the
    onboarding documentation process on Remundo.

# 6. Getting started

To use the system, you must configure your API integration to
authenticate with our platform. This section guides you through
obtaining your API key and accessing the Remundo Admin UI.

## 6.1. Obtaining an API key

API keys are managed as part of the user's account on the Upwork
platform. To obtain an API key, start the account creation process here
[here.](https://sandbox.upwork.remundo.com/register)

After this you will need to verify your email, when you receive a
verification email at your email address click the verification link to
finish the account creation process. Once this is completed this email
address will be associated to an API key.

## 6.2. Accessing the Admin UI

For a user to access the Upwork Admin UI, they must be added to an Microsoft Entra group which we manage.
Once the user is added they will be able to view the 'API Reference' pages to be able to get more familiar with our system and how
it works. 
Please contact support if you have an account you would like to add.

## 6.3. Viewing the API keys

To view the API key please navigate to the operations tab and
select an operation; the API key will be embedded in one of the inputs
for you to use. It can be found
[here.](https://sandbox.upwork.admin.remundo.com/api-reference/schemas/submit-employee/1.0)

## 6.4. Authentication

The system uses **API keys** to authenticate requests made by your API
integration. An API key is a unique token that authorises your client to
interact with the system securely. If you have not yet obtained an API
key, please refer [here](#obtaining-an-api-key) to obtain one.

Once you have obtained your API key, it must be included in the
`X-Api-Key` header of any requests made to our API. This header ensures
that your integration is properly authenticated.

**Examples**

cURL:
```bash
curl --location 'https://sandbox.api.baas.remundo.com/api/v1/XML-INT/organizations/123' \
--header 'X-Api-Key: YOUR-API-KEY'
```

C#:
```csharp
var client = new HttpClient();
client.DefaultRequestHeaders.Add("X-Api-Key", "YOUR-API-KEY");
var response = await client.GetAsync("https://sandbox.api.baas.remundo.com/api/v1/XML-INT/organizations/123");
```

## 6.5. Subscribe to Remundo updates

To register for live updates, make a GET request to the following
endpoints to our API to retrieve a token and establish a WebSocket
connection:

```csharp
// all notifications
var apiUrl = $"https://dev.api.baas.remundo.com/pubsub/subscribe/upwork-zgm5s";

// for a specific contract
var apiUrl = $"https://dev.api.baas.remundo.com/pubsub/subscribe/upwork-zgm5s/workorders/{contractId}";

using var httpClient = new HttpClient();
var response = await httpClient.GetStringAsync(apiUrl);

using var ws = new ClientWebSocket();
await ws.ConnectAsync(new Uri(response), CancellationToken.None);

var buffer = new byte[1024];
while (ws.State == WebSocketState.Open)
{
    var result = await ws.ReceiveAsync(buffer, CancellationToken.None);
    var message = Encoding.UTF8.GetString(buffer, 0, result.Count);
    
    try
    {
        var data = JsonSerializer.Deserialize<JsonElement>(message);
    }
    catch (JsonException ex)
    {
        Console.WriteLine("Failed to parse message: " + ex.Message);
    }
}
```

If you are using the [Admin UI](https://sandbox.upwork.admin.remundo.com/api-reference/schemas/submit-employee/1.0):

-   Pick any schema under Operations

-   On the top right corner, click on 'Live
    Updates'
    
    
-   Click 'Subscribe' for a specific tenant or switch to subscribe to a
    specific contract/worker.


# 7. Organization

**Overview**

An Organization in Remundo represents a company or other entity that manages workers. Organizations are the core unit around which workers, and onboarding offers are structured. They serve as the starting point for the engagement process, connecting every step to a specific organization and grouping workers under a single identity.

They enable:

-   Onboarding and offers

-   Worker management

Here is a breakdown of the model of the organization:

| Field | Type | Description |
|-------|------|-------------|
| Id | string | Unique identifier for the organization |
| Name | string | The official name of the organization |
| Country | string | Country iso code where the organization is registered |
| RegNum | string? | Registration number of the organization (optional) |
| TaxId | string? | Tax identifier for the organization (optional) |
| AddressLine | string | Primary address of the organization |
| City | string | City where the organization is located |
| PostalCode | string | Postal code of the organization's address |
| DialCode | string | Dialling code associated with the organization's phone numbers country |
| PhoneNumber | string? | Organization's Contact phone number (optional) |
| CurrencyIsoCode | string | ISO currency code representing the organization's default currency |
| CreatorId | string | ID of the user who created the organization |
| TenantId | string | Identifier for the tenant associated with the organization |
| DunAndBradstreetNo | string? | D-U-N-S Number for international business identification (optional) |
| GroupCode | string? | Code representing a group of related organizations (optional) |
| Managers | IEnumerable<string> | List of manager IDs responsible for the organization |
| Contacts | Dictionary<string, Contact> | Dictionary of contact persons within the organization, identified by the email |
| CreatedAt | DateTime | Timestamp indicating when the organization was created |
| InvoicingCurrency | string? | Currency used for invoicing (optional) |
| TimesheetEnabled | bool | Indicates if timesheet functionality is enabled |
| ExpenseEnabled | bool | Indicates if expense tracking is enabled |
| AbsenceEnabled | bool | Indicates if absence management is enabled |
| AutoTimesheetApprovalEnabled | bool | Enables automatic approval of timesheets |

# 8. Work order

Work Orders in Remundo are defined by the **Model** representing a
worker within the platform. The fields included in this table are those
that may not be immediately clear or whose purpose is essential for
developers to understand (this **IS NOT** the **FULL** model):

| Field | Type | Description |
|-------|------|-------------|
| Id | string | Unique identifier for the contract, known as the Worker ID |
| CurrencyIsoCode | string | ISO code representing the currency associated with the contract |
| StartDate | DateTime | Start date of the employment or contract |
| EndDate | DateTime? | Optional end date, marking the expiration or termination |
| EndDateType | EndDateType | Specifies whether is `OpenEnded`, `Custom`, or `Invalid` |
| FirstName | string | First name of the worker associated with the contract |
| LastName | string | Last name of the worker associated with the contract |
| FullName | string? | Full name of the worker, if available |
| DateOfBirth | DateTime? | Worker's date of birth (optional) |
| Email | string | Email address associated with the worker |
| NationalityIsoCode | string | ISO code representing the nationality of the worker |
| TeamId | string | Identifier for the team to which the worker belongs |
| BillingEntityId | string | Identifier for the billing entity managing payments related to the contract |
| ServiceCompanyId | string? | Optional identifier for the service company associated with the worker |
| Country | string | ISO code of the country where effective |
| City | string | City where the worker is located |
| Title | string | Job title or position held by the worker |
| NoticePeriod | NoticePeriod | Information about the notice period required to end the contract |
| EngagementType | string | Type of engagement (e.g., full-time, part-time) |
| VariableCompensationSum | decimal | Sum of variable compensation, such as bonuses or commission |
| Status | EorInstanceStatus | Current status (e.g., `Active`, `Pending`, `Deactivated`) |
| WorkVisaStatus | string | Status of the worker's visa if applicable |
| WorkVisaConfirmedByCandidate | bool | Indicates whether the candidate has confirmed their visa status |
| WorkVisaConfirmedByEorc | bool | Indicates whether the client has confirmed the worker's visa status |
| TotalWeeklyHours | decimal? | Total number of weekly working hours as specified in the contract |
| Allowance | Dictionary<string, decimal> | Mapping of various allowances associated with the worker's contract |
| WorkOrderReady | bool | Indicates whether the work order has been finalized and is ready for processing |
| WorkOrderUploaded | bool | Indicates whether the work order has been uploaded to the system |
| PricingEnabled | bool | Indicates whether the order includes pricing details |
| DepositPaid | bool | Indicates whether the initial deposit has been paid |
| DepositCleared | bool | Indicates whether the deposit has cleared |
| Deposit | decimal | The amount of the deposit required for the contract |
| TimesheetsEnabled | bool | Specifies whether timesheet tracking is enabled for the contract |
| ContractSignedAt | DateTime? | Date and time when was signed |
| TotalMonthlyGrossSalary | decimal | Total gross salary per month as specified in the contract |
| MonthlyGrossSalaryElements | Dictionary<string, decimal> | Breakdown of gross salary components on a monthly basis |
| TotalMonthlyAllowances | decimal | Total monthly allowances associated with the contract |
| MonthlyAllowanceElements | Dictionary<string, decimal> | Breakdown of allowances on a monthly basis |
| AgreementCode | string? | Unique code for identifying the specific agreement associated with the contract |
| WorkOrderCode | string? | Unique code for identifying the specific work order |
| CreatedAt | DateTime | Timestamp indicating when was created |

The **EorInstanceStatus** that we find as an object type for the field
'Status' above, represents the current state of a worker\'s onboarding
process within the system. This status progresses through various
stages, reflecting the state of the order from creation to final
verification. This is the object that is returned for the 'Status'
field.

| Status | Description |
|--------|-------------|
| **Draft** | The work order has been created but has not yet been shared with the candidate |
| **Pending** | The order is in a pending state, waiting for either the client or the worker to complete specific actions related to the engagement |
| **Required** | Action is required by either the client or the worker |
| **Active** | The work order is currently valid and operational |
| **Accepted** | The agreement terms have been accepted |
| **Deactivated** | The work order is no longer active, typically due to termination or cancellation |
| **Archived** | The work order has been stored for record-keeping purposes and is no longer active |
| **Expired** | The work order has reached its end date and is no longer valid |
| **EorcSigned** | The work order has been signed by the client |
| **ClearancePending** | A deposit is required and has not yet been cleared |
| **CandidateSignPending** | Agreement is ready to be signed by the candidate |
| **CandidateSigned** | The candidate has successfully signed the agreement |
| **JoiningDocumentsApprovalPending** | The required onboarding documents are awaiting approval |
| **JoiningDocumentsFailed** | The submitted onboarding documents failed the verification process |
| **JoiningDocumentsVerified** | All onboarding documents have been successfully verified and approved |

# 9. Signing links

A **signing link** is a unique time sensitive URL that allows users to
sign the work order electronically directly through a browser. The
signing link **expires after 45 minutes** after which a new link will
need to be generated.

Once a link has been retrieved it can either be embedded or directly
accessed to navigate to the electronic signing session.

## 9.1. Direct

To directly access the link, add the link as a href in an \<a\> tag:

```html
<a href="https://signing-link.com" target="_blank">Sign Work Order</a>
```

## 9.2. Embedded

To embed the link in your application, use an iframe where the src is the link that has been generated:

```html
<iframe src="https://signing-link.com"></iframe>
```

# 10. Submit employee

This process handles the entire workflow of creating an employee record,
generating the employment agreement for the candidate, and creating the
work order for the client.

## 10.1. Credentials required

-   **API Key**

## 10.2. Required inputs

1.  **OrganizationId**: Pick an organization and retrieve its ID.

2.  **Country**: Select the country and provide its ISO code.

3.  **Unique Identifier (ContractId)**: Generate a unique identifier to
    be used as the ID.

## 10.3. Payload

Use the provided schema to structure your data. The **ContractId** in the schema is your unique identifier. Fields like **Job Location**, **Country**, **City**, and **Region** should be derived from the selected country. The **OrganizationId** should be the ID of the chosen organization. Populate the schema and post the data to the API endpoint.

## 10.4. Response

The response will return the **ContractId**, which is the unique identifier for this process.

## 10.5. Live updates

You can subscribe to live updates to track the stages of the creation process.

Schema example:

```json
{
  "Type": "SubmitEmployee",
  "Source": "contracting",
  "Id": "d05edfa0-1762-4f40-b29a-08ba139829a1",
  "Time": "2025-03-25T13:27:04Z",
  "DataContentType": "application/json",
  "DataSchema": "submit-employee/1.0",
  "Data": {
    "CorrelationId": "eecee047-e00e-4b73-b0e1-b986c4696b0e",
    "ForeignId": "eecee047-e00e-4b73-b0e1-b986c4696b0e",
    "OrganizationId": "80b533d0-7198-43eb-ac14-041ea1d07593",
    "CreatorId": "jY47lzodYEUh7UoRT50baE04J0K2",
    "PriceId": "eecee047-e00e-4b73-b0e1-b986c4696b0e",
    "EngagementType": "employee",
    "EmployeeDetails": {
      "FirstName": "Joe",
      "LastName": "Bloggs",
      "Email": "joebloggs@test.com",
      "Phone": {
        "Number": "020-1234-5678",
        "Dial": "\\u002B44",
        "CountryIsoCode": "GB"
      },
      "TeamId": "design-team",
      "DateOfBirth": "1989-08-15",
      "Nationality": "GB",
      "AddressLine1": "10 Downing Street",
      "CountryIsoCode": "GB",
      "Postcode": "SW1A 2AA",
      "CityRegion": "London",
      "DocumentNumber": "123456789",
      "DocumentType": "passport",
      "DocumentIssuingCountry": "GB"
    },
    "JobLocation": {
      "Country": "SG",
      "City": "London",
      "Region": "Greater London"
    },
    "JobDetails": {
      "Title": "UX Engineer",
      "Description": "A very important job."
    },
    "JobSchedule": {
      "TotalWeeklyHours": 40,
      "ScheduleType": "Regional Standard",
      "WeekSchedule": {
        "Monday": {
          "Start": "09:00",
          "End": "17:00",
          "Duration": 480
        },
        "Tuesday": {
          "Start": "09:00",
          "End": "17:00",
          "Duration": 480
        },
        "Wednesday": {
          "Start": "09:00",
          "End": "17:00",
          "Duration": 480
        },
        "Thursday": {
          "Start": "09:00",
          "End": "17:00",
          "Duration": 480
        },
        "Friday": {
          "Start": "09:00",
          "End": "17:00",
          "Duration": 480
        },
        "Saturday": {
          "Start": "00:00",
          "End": "00:00",
          "Duration": 0
        },
        "Sunday": {
          "Start": "00:00",
          "End": "00:00",
          "Duration": 0
        }
      }
    },
    "StartDateAndSalary": {
      "StartDate": "2025-03-25T13:27:04Z",
      "Salary": 12345,
      "BillingEntityId": "80b533d0-7198-43eb-ac14-041ea1d07593",
      "CurrencyIsoCode": "GBP",
      "EndDate": "2025-06-25T13:27:04Z",
      "Months": 12,
      "TimeUnit": "monthly",
      "PayRate": 1028.75
    },
    "InvoicingCurrency": "GBP",
    "TenantId": "XML-INT"
  }
}
```

# 11. Get all organizations

`https://dev.api.baas.remundo.com/api/v1/upwork-zgm5s/organizations`

This endpoint retrieves all the created organizations. The Organization
ID is frequently used across various API endpoints. Depending on the
endpoint you are working with, you will need to include the
**Organization ID** when sending an API request. Upon successful
execution, the API will return a JSON payload containing the requested
data.

### Response

# 12. Get organization by ID

`https://dev.api.baas.remundo.com/api/v1/upwork-zgm5s/organizations/{organizationId}`

Retrieves detailed information of a specific organization by its ID. The
organization ID is crucial because it directly identifies the specific
organization. The request requires the 'organizationId' to be present.

### Response

# 13. Get work order by ID

`https://dev.api.baas.remundo.com/api/v1/upwork-zgm5s/organizations/{organizationId}/workers/{workerId}`

**Workorder ID**

Whenever the API references the **Worker ID**, it is referring to the unique identifier for this contract. Each work order is specific to a worker, and this ID is used to link the correct individual.

The **Worker ID** is crucial for various API interactions, such as:

-   Retrieving worker invite or signing links.
-   Fetching the details.
-   Checking the status.

These use cases will be explained in detail later in the documentation.

This endpoint is used to simply retrieve all the information to do with the Work Order based on the unique identifier of the work order (worker Id / Id). Within the request we send off, we would need to type in the 'organization id' the contract/worker belongs to, and then the 'worker id', and click 'Send API request' when we want to retrieve the JSON payload for information specific to the contract.

### Response

# 14. Get work order signing link

`https://dev.api.baas.remundo.com/api/v1/upwork-zgm5s/organizations/{organizationId}/workers/{workerId}/work-orders/link`

See [Signing Links](#signing-links) for an overview of how signing links function.

A **Work Order Signing Link** is a unique, time-sensitive URL that enables users to sign a **Work Order** electronically. A **Work Order** is a legally binding document between the client and **Remundo**. It formalises the agreement between both parties and must be signed before the process can proceed.

Signing the Work Order is a crucial step in finalising contractual obligations, and failure to sign will prevent further progression within the system.

### Response

The endpoint returns a response in the text/plain format, containing the signing link as a plain text string. The link can be used to sign the work order electronically.

# 15. Get agreement signing link

`https://dev.api.baas.remundo.com/api/v1/upwork-zgm5s/organizations/{organizationId}/workers/{workerId}/agreements/link`

See [Signing Links](#signing-links) for an overview of how signing links function.

An **Agreement Signing Link** is a unique, time-sensitive URL that enables candidates to sign an agreement electronically. An **Agreement** is a legally binding document between the **candidate** and **Remundo**. It formalises the contractual relationship between both parties and must be signed before the engagement can become active.

Signing the agreement is an essential step in finalising contractual obligations, and failure to sign will prevent the activation of the engagement.

### Response

The endpoint returns a response in the text/plain format, containing the signing link as a plain text string. The link can be used to sign the work order electronically.

# 16. Get candidate invite link

`https://dev.api.baas.remundo.com/api/v1/upwork-zgm5s/organizations/{organizationId}/workers/{email}/invite-link`

After an Employment Agreement is signed, you can get a unique,
time-sensitive link to invite a candidate to the platform. With this
link, the candidate will be able to access their Remundo account.

You can generate one in our admin UI by going to References\>Gets\>Get
Candidate Invite Link:

# 17. Get work order status

`https://dev.api.baas.remundo.com/api/v1/upwork-zgm5s/organizations/{organizationId}/workers/{workerId}/status`

This endpoint is used retrieve the status of the worker based on the id of the work order (worker Id / Id). Within the request, the 'organizationId' the worker belongs to also needs to be provided.

### Response

# 18. Statuses and events

| Event | Description |
|-------|-------------|
| OrganizationCreated | Organization has been created |
| EmployeeEngagementStarted | A worker has been created |
| WorkOrderCreated | Work Order PDF has been created |
| WorkOrderReady | Work Order PDF is ready for electronic signing |
| WorkOrderSigned | Work Order PDF has been signed |
| EmploymentAgreementCreated | Agreement PDF has been created |
| EmploymentAgreementReady | Agreement PDF is ready for electronic signing |
| EmploymentAgreementSigned | Agreement PDF has been signed |
| OnboardingDocumentLoaded | Onboarding Document ready for electronic signing |
| OnboardingDocumentCompleted | Onboarding Document has been signed |

# 19. Support

If you have any questions or need support, please contact our **Slack
support channel** <https://remundosupport.slack.com/>

# 20. Common issues

## 20.1. Unable to access Remundo Admin UI

If you are unable to access the Admin UI, the most likely cause is that you have not been added to **Remundo's internal Azure group**. Without the appropriate group membership, you are not authorised to view the Admin UI. To resolve this issue, please contact our **Slack support channel** see the [Support](#support) section. Once you reach out, you will be added to the Azure group, granting you the necessary permissions to access the Admin UI.

Examples:

## 20.2. Why can't I see the API reference in the Remundo Admin UI

If you can access the Upwork Admin UI but cannot see the **API Integrations Reference** tab, the issue may be related to your account setup.

To resolve verify the account has been created at the instructions [here.](#obtaining-an-api-key) If this does not work make sure that the email you used to sign up matches the email added to our internal Azure group. Mismatches will prevent the API References tab from appearing.

## 20.3. Why does every request return 401

If every API request you make returns a **401 Unauthorized** error, it is likely due to an incorrect or missing `X-Api-Key` header in your requests.

To resolve Verify key setup at [Getting Started.](#getting-started) Regenerate the Api key by using an operation on the Api reference or check that the header `X-Api-Key` is being applied correctly.

In this scenario you may have not set the `X-Api-Key` header correctly causing requests to our API to be unauthorized. See [Getting Started](#getting-started) to setup the API key or navigate here to try regenerating the key.

