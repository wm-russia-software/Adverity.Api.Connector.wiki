# Adverity.Api.Datatap.Connector

<table>
<tbody>
<tr>
<td><a href="#authentication">Authentication</a></td>
<td><a href="#baseapihandler">BaseApiHandler</a></td>
</tr>
<tr>
<td><a href="#connections">Connections</a></td>
<td><a href="#datastreams">Datastreams</a></td>
</tr>
<tr>
<td><a href="#fetching">Fetching</a></td>
<td><a href="#connection">Connection</a></td>
</tr>
<tr>
<td><a href="#connectiontype">ConnectionType</a></td>
<td><a href="#datacollectionerror">DataCollectionError</a></td>
</tr>
<tr>
<td><a href="#datapagescontainer\`1">DataPagesContainer&lt;T&gt;</a></td>
<td><a href="#datastream">Datastream</a></td>
</tr>
<tr>
<td><a href="#datastreampermissions">DatastreamPermissions</a></td>
<td><a href="#datastreamstack">DatastreamStack</a></td>
</tr>
<tr>
<td><a href="#datastreamtype">DatastreamType</a></td>
<td><a href="#extract">Extract</a></td>
</tr>
<tr>
<td><a href="#extractmetadata">ExtractMetadata</a></td>
<td><a href="#job">Job</a></td>
</tr>
</tbody>
</table>


## Authentication

Authentication handler

### Constructor(apiUrl)

Initializes a new instance of the <a href="#authentication">Authentication</a> class.

| Name | Description |
| ---- | ----------- |
| apiUrl | *System.String*<br>API url |

### GetEndpointsList(token)

Getting a list of API endpoints

| Name | Description |
| ---- | ----------- |
| token | *System.String*<br>Token |

#### Returns

List of endpoints

*System.Net.Http.HttpRequestException:* Unable to get a list of endpoints to Adverity Datatap API.

### GetToken(userName, password)

Getting token

| Name | Description |
| ---- | ----------- |
| userName | *System.String*<br>User name |
| password | *System.String*<br>Password |

#### Returns

Token

*System.Net.Http.HttpRequestException:* Unable to get an access token to Adverity Datatap API.


## BaseApiHandler

Base api handler class

### Constructor(apiUrl, token)

Initializes a new instance of the <a href="#baseapihandler">BaseApiHandler</a> class.

| Name | Description |
| ---- | ----------- |
| apiUrl | *System.String*<br>API url |
| token | *System.String*<br>Token |

### ApiUrl

API url

### GetDataFromApi(url, verb)

Gets data from API

| Name | Description |
| ---- | ----------- |
| url | *System.String*<br>Url |
| verb | *RestSharp.Method*<br>Verb |

#### Returns

Data from api as string

*System.Net.Http.HttpRequestException:* Unable to get data from Adverity Datatap API with method {verb}. Url: {url}

### GetDataFromApi\`\`1(url, verb)

Gets data from API

#### Type Parameters

- T - Type

| Name | Description |
| ---- | ----------- |
| url | *System.String*<br>Url |
| verb | *RestSharp.Method*<br>Verb |

#### Returns

Data of type T

*System.Net.Http.HttpRequestException:* Unable to get data from Adverity Datatap API with method {verb}. Url: {url}

### Token

Token


## Connections

Connections handler

### Constructor(apiUrl, token)

Initializes a new instance of the <a href="#connections">Connections</a> class.

| Name | Description |
| ---- | ----------- |
| apiUrl | *System.String*<br>API url |
| token | *System.String*<br>Token |

### GetConnectionOptions(connectionTypeId)

Gets connection options

| Name | Description |
| ---- | ----------- |
| connectionTypeId | *System.Int32*<br>Connection type id |

#### Returns

Connection options

### GetConnectionsList(connectionTypeId, pageNumber)

Gets connections list

| Name | Description |
| ---- | ----------- |
| connectionTypeId | *System.Int32*<br>Connection type id |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

List of connections

### GetConnectionsList(connectionTypeId)

Gets connections list

| Name | Description |
| ---- | ----------- |
| connectionTypeId | *System.Int32*<br>Connection type id |

#### Returns

List of connections

### GetConnectionTypesList

Gets connection types list

#### Returns

List of connection types

### GetConnectionTypesList(pageNumber)

Gets connection types list

| Name | Description |
| ---- | ----------- |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

List of connection types


## Datastreams

Datastreams handler

### Constructor(apiUrl, token)

Initializes a new instance of the <a href="#datastreams">Datastreams</a> class.

| Name | Description |
| ---- | ----------- |
| apiUrl | *System.String*<br>API url |
| token | *System.String*<br>Token |

### GetDatastreamOptions(dataStreamTypeId)

Gets datastreams options

| Name | Description |
| ---- | ----------- |
| dataStreamTypeId | *System.Int32*<br>Datastream type id |

#### Returns

Datastream options

### GetDatastreamsList

Gets datastreams list

#### Returns

List of datastreams

### GetDatastreamsList(datastreamTypeId, pageNumber)

Gets datastreams list

| Name | Description |
| ---- | ----------- |
| datastreamTypeId | *System.Int32*<br>Datastream type id |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

List of datastreams

### GetDatastreamsList(pageNumber)

Gets datastreams list

| Name | Description |
| ---- | ----------- |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

List of datastreams

### GetDatastreamsListByType(dataStreamTypeId)

Gets datastreams list by type

| Name | Description |
| ---- | ----------- |
| dataStreamTypeId | *System.Int32*<br>Datastream type id |

#### Returns

List of datastreams

### GetDatastreamTypesList

Gets datastream types list

#### Returns

List of datastream types

### GetDatastreamTypesList(pageNumber)

Gets datastream types list

| Name | Description |
| ---- | ----------- |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

List of datastream types


## Fetching

Fetching handler

### Constructor(apiUrl, token)

Initializes a new instance of the <a href="#fetching">Fetching</a> class.

| Name | Description |
| ---- | ----------- |
| apiUrl | *System.String*<br>API url |
| token | *System.String*<br>Token |

### GetAllExtractsList

Gets all data extracts list

#### Returns

Data extracts list

### GetAllExtractsList(pageNumber)

Gets all data extracts list

| Name | Description |
| ---- | ----------- |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

Data extracts list

### GetDataCollectionErrorsList

Gets data collection errors/issues list

#### Returns

List of errors/issues

### GetDataCollectionErrorsList(pageNumber)

Gets data collection errors/issues list

| Name | Description |
| ---- | ----------- |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

List of errors/issues

### GetExtract(extractId)

Get data extract in tsv format

| Name | Description |
| ---- | ----------- |
| extractId | *System.Int32*<br>Data extract id |

#### Returns

Extract data as tsv

### GetExtractsList(datastreamId, pageNumber)

Gets data extracts lists

| Name | Description |
| ---- | ----------- |
| datastreamId | *System.Int32*<br>Datastream id |
| pageNumber | *System.Int32*<br>Page number |

#### Returns

Data extracts list

### GetExtractsList(datastreamId)

Gets data extracts list

| Name | Description |
| ---- | ----------- |
| datastreamId | *System.Int32*<br>Datastream id |

#### Returns

Data extracts list

### RunFetch(datastreamId, startDate, endDate)

Starts data fetching

| Name | Description |
| ---- | ----------- |
| datastreamId | *System.Int32*<br>Datastream id |
| startDate | *System.DateTime*<br>Start date |
| endDate | *System.DateTime*<br>End date |

#### Returns

Fetch result

*System.Net.Http.HttpRequestException:* Unable to get data from Adverity Datatap API with method {Method.POST}. Url: {url}


## Connection

Connection

### App

Application id

### ClientLogin

Client login

### Id

Id

### IsAgency

Is agency account

### Name

Name

### Stack

Stack


## ConnectionType

Connection type

### Connections

Query string to the API to get connections

### Id

Id

### Name

Name

### Slug

Inner name

### Url

Url


## DataCollectionError

Data collection error

### Ack

Is error acknowledged

### AckGroupUrl

Url for group acknowledgement action

### AckUrl

Url for acknowledgement action

### Datastream

Datastream

### DatastreamInsightsUrl

Url for datastram insights

### End

End date of the extract which generated error

### Extract

Extract

### Id

Id

### Job

Data gathering job

### MappingEntriesChangeUrl

Url for mapping entries change

### MappingTableChangeUrl

Url for mapping table change

### Message

Message

### Occurrences

Number of occurrences

### RetryGroupUrl

Url for group retry action

### RetryUrl

Url for retry action

### Start

Start date of the extract which generated error

### TargetColumnChangeUrl

Url for target column change

### TransformationConfigUrl

Url for transformation config

### TypeLabel

Type

### Url

Url


## DataPagesContainer&lt;T&gt;

Container for data with paging

#### Type Parameters

- T - Container data type

### Count

Number of elements

### NextPage

Api request url for getting next page

### PreviousPage

Api request url for getting previous page

### Results

Results


## Datastream

Datastream

### AbsoluteUrl

Absolute Url

### AppLabel

Application label

### ChangeUrl

Url for changing action

### Creator

Creator username

### DatastreamTypeId

Datastream type id

### Enabled

Is enabled

### ExtractsStreamUrl

Url for extracts stream

### ExtractsUrl

Url for extracts

### FetchUrl

Url for fetch action

### Id

Id

### LogoUrl

Logo url

### Name

Name

### NextRunDateTime

Date nad time for the next run

### OverviewUrl

Url for overview

### Slug

Inner name

### Stack

Stack

### StackId

Stack id

### SupportsExtendedIntervals

Is extended intervals supported

### Updated

Date and time of last update

### Url

Url


## DatastreamPermissions

Datastream permissions

### IsDatastreamManager

Is user manager of datastream


## DatastreamStack

Datastream stack

### ChangeUrl

Url for change action

### ExtractsUrl

Url for accessing extracts

### Id

Id

### IssuesUrl

Url for accessing issues

### Name

Name

### OverviewUrl

Url for overview

### Permissions

Permissions

### Slug

Inner name

### Url

Url


## DatastreamType

Datastream type

### ConnectionTypes

Connection types

### CreateUrl

Url for create action

### Datastreams

Datastreams

### Id

Id

### LogoUrl

Logo url

### Name

Name

### Slug

Inner name

### Url

Url


## Extract

Data extract

### ColumnsQuantity

Columns quantity

### Created

Creation date and time

### DashboardUrl

Url for dashboard access

### Datastream

Datastream

### DownloadUrl

Url for extract download

### ExploreUrl

Url for explore

### FileSize

File size

### Id

Id

### Metadata

Metadata

### Name

Name

### PreviewUrl

Url for extract preview

### RefetchUrl

Url for refetching action

### RequeueUrl

Url for requeue

### RowsQuantity

Rows quantity

### Scheduled

Date and time of scheduled run

### StateColor

State color

### StateLabel

State

### Tags

Tags


## ExtractMetadata

Extracts metadata

### DatastreamExtractRangeEnd

Datastreams extract range end data

### DatastreamExtractRangeStart

Datastreams extract range start data

### ExtractDate

Date of the extract

### ManagedName

Managed name

### OriginJobId

Job id

### Pivots

Pivots


## Job

Data gathering job

### JobEnd

Date and time of job end

### JobStart

Date and time of job start

### RangeEnd

Data extract range end date

### RangeStart

Data extract range start date

### Scheduled

Date and time of scheduled run

### Url

Url
