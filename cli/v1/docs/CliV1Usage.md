# CliV1Usage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiVersion** | Pointer to **string** | APIVersion defines the schema version of this representation of a resource. | [optional] [readonly] 
**Kind** | Pointer to **string** | Kind defines the object this REST resource represents. | [optional] [readonly] 
**Id** | Pointer to **string** | ID is the \&quot;natural identifier\&quot; for an object within its scope/namespace; it is normally unique across time but not space. That is, you can assume that the ID will not be reclaimed and reused after an object is deleted (\&quot;time\&quot;); however, it may collide with IDs for other object &#x60;kinds&#x60; or objects of the same &#x60;kind&#x60; within a different scope/namespace (\&quot;space\&quot;). | [optional] [readonly] 
**Metadata** | Pointer to [**ObjectMeta**](ObjectMeta.md) |  | [optional] 
**Os** | Pointer to **string** | Operating system of the CLI binary used to run the command | [optional] 
**Arch** | Pointer to **string** | Architecture of the CLI binary used to run the command | [optional] 
**Version** | Pointer to **string** | Version of the CLI binary used to run the command | [optional] 
**Command** | Pointer to **string** | CLI command that was run | [optional] 
**Flags** | Pointer to **[]string** | Names of the flags passed with the CLI command | [optional] 
**Error** | Pointer to **bool** | If an error occurred while running the CLI command | [optional] 
**StackFrames** | Pointer to **[]string** | Line numbers of the stack trace from a panic | [optional] 
**AgentEnvVars** | Pointer to **[]string** | Names of environment variables matched against known AI agent signatures | [optional] 
**AgentProc** | Pointer to **string** | Process name of the nearest AI agent ancestor found in the invoking process tree | [optional] 
**AgentArgv** | Pointer to **string** | Argv pattern matched on the nearest AI agent ancestor, corroborating agent_proc | [optional] 
**IdeHost** | Pointer to **string** | Process name of the nearest known code editor/IDE ancestor found in the invoking process tree | [optional] 
**Interactive** | Pointer to **string** | Three-character TTY state of stdin/stdout/stderr at invocation time, e.g. \&quot;ioe\&quot; or \&quot;---\&quot; | [optional] 
**ChainShape** | Pointer to **string** | One character per process ancestor, encoding the shape of the process tree above the CLI | [optional] 
**CmdWrappers** | Pointer to **[]string** | Process names of wrapper commands found in the invoking process tree, nearest first | [optional] 
**CiProviders** | Pointer to **[]string** | Normalized CI provider identifiers detected in the environment | [optional] 
**AgentTables** | Pointer to **string** | Revision identifier of the fingerprint tables used to produce the other agent-detection fields | [optional] 
**RetryCount** | Pointer to **int32** | How many times the command&#39;s Confluent Cloud API requests were retried, in total: every attempt after a request&#39;s first, whatever caused it, such as an HTTP 429, a 5xx response, or a connection error. 0 when nothing was retried.  Absent from reports sent by CLI versions that predate this attribute, which do not report retries.  | [optional] 
**RetriesExhausted** | Pointer to **bool** | If at least one of the command&#39;s API requests stopped because it had no retries left, so the CLI gave up on it. When &#x60;retry_count&#x60; is greater than 0 and this is &#x60;false&#x60;, the retries did not run out; the command can still have failed for another reason, which &#x60;error&#x60; reports.  A request cut short because the command was interrupted while it waited to retry, such as on Ctrl-C, does not count as exhausted.  | [optional] 
**RetryAfterTooLong** | Pointer to **bool** | If at least one of the command&#39;s API requests stopped without retrying because the server&#39;s &#x60;Retry-After&#x60; header, on an HTTP 429 or 503 response, asked for a longer wait than the CLI allows, so the CLI returned the error instead of waiting. Such a request does not count as exhausted.  | [optional] 
**RetryStatusCode** | Pointer to **int32** | The HTTP status code that last caused a retry of the request described by &#x60;retry_endpoint&#x60;, such as 429 or 503, or the status whose &#x60;Retry-After&#x60; was too long. 0 if that attempt received no response, such as on a connection error.  The request described is the first one that exhausted its retries, or if none did, the first one that stopped on a long &#x60;Retry-After&#x60;, or if none did, the first one that was retried. Omitted when nothing was retried and no request stopped on a long &#x60;Retry-After&#x60;.  | [optional] 
**RetryEndpoint** | Pointer to **string** | The Confluent Cloud API endpoint of the request that &#x60;retry_status_code&#x60; describes, named by its HTTP method followed by the API group, version, and top-level collection of its path, such as &#x60;GET cmk/v2/clusters&#x60;. Omitted when nothing was retried and no request stopped on a long &#x60;Retry-After&#x60;.  No value taken from the request is reported: path segments after the top-level collection, which hold resource IDs and names, and the query string are dropped. A path that does not start with an API group and version, such as a Schema Registry path, is reported as the method followed by &#x60;other&#x60;.  | [optional] 

## Methods

### NewCliV1Usage

`func NewCliV1Usage() *CliV1Usage`

NewCliV1Usage instantiates a new CliV1Usage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCliV1UsageWithDefaults

`func NewCliV1UsageWithDefaults() *CliV1Usage`

NewCliV1UsageWithDefaults instantiates a new CliV1Usage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiVersion

`func (o *CliV1Usage) GetApiVersion() string`

GetApiVersion returns the ApiVersion field if non-nil, zero value otherwise.

### GetApiVersionOk

`func (o *CliV1Usage) GetApiVersionOk() (*string, bool)`

GetApiVersionOk returns a tuple with the ApiVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiVersion

`func (o *CliV1Usage) SetApiVersion(v string)`

SetApiVersion sets ApiVersion field to given value.

### HasApiVersion

`func (o *CliV1Usage) HasApiVersion() bool`

HasApiVersion returns a boolean if a field has been set.

### GetKind

`func (o *CliV1Usage) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *CliV1Usage) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *CliV1Usage) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *CliV1Usage) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetId

`func (o *CliV1Usage) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CliV1Usage) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CliV1Usage) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *CliV1Usage) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMetadata

`func (o *CliV1Usage) GetMetadata() ObjectMeta`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *CliV1Usage) GetMetadataOk() (*ObjectMeta, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *CliV1Usage) SetMetadata(v ObjectMeta)`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *CliV1Usage) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetOs

`func (o *CliV1Usage) GetOs() string`

GetOs returns the Os field if non-nil, zero value otherwise.

### GetOsOk

`func (o *CliV1Usage) GetOsOk() (*string, bool)`

GetOsOk returns a tuple with the Os field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOs

`func (o *CliV1Usage) SetOs(v string)`

SetOs sets Os field to given value.

### HasOs

`func (o *CliV1Usage) HasOs() bool`

HasOs returns a boolean if a field has been set.

### GetArch

`func (o *CliV1Usage) GetArch() string`

GetArch returns the Arch field if non-nil, zero value otherwise.

### GetArchOk

`func (o *CliV1Usage) GetArchOk() (*string, bool)`

GetArchOk returns a tuple with the Arch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArch

`func (o *CliV1Usage) SetArch(v string)`

SetArch sets Arch field to given value.

### HasArch

`func (o *CliV1Usage) HasArch() bool`

HasArch returns a boolean if a field has been set.

### GetVersion

`func (o *CliV1Usage) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *CliV1Usage) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *CliV1Usage) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *CliV1Usage) HasVersion() bool`

HasVersion returns a boolean if a field has been set.

### GetCommand

`func (o *CliV1Usage) GetCommand() string`

GetCommand returns the Command field if non-nil, zero value otherwise.

### GetCommandOk

`func (o *CliV1Usage) GetCommandOk() (*string, bool)`

GetCommandOk returns a tuple with the Command field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommand

`func (o *CliV1Usage) SetCommand(v string)`

SetCommand sets Command field to given value.

### HasCommand

`func (o *CliV1Usage) HasCommand() bool`

HasCommand returns a boolean if a field has been set.

### GetFlags

`func (o *CliV1Usage) GetFlags() []string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *CliV1Usage) GetFlagsOk() (*[]string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *CliV1Usage) SetFlags(v []string)`

SetFlags sets Flags field to given value.

### HasFlags

`func (o *CliV1Usage) HasFlags() bool`

HasFlags returns a boolean if a field has been set.

### GetError

`func (o *CliV1Usage) GetError() bool`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *CliV1Usage) GetErrorOk() (*bool, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *CliV1Usage) SetError(v bool)`

SetError sets Error field to given value.

### HasError

`func (o *CliV1Usage) HasError() bool`

HasError returns a boolean if a field has been set.

### GetStackFrames

`func (o *CliV1Usage) GetStackFrames() []string`

GetStackFrames returns the StackFrames field if non-nil, zero value otherwise.

### GetStackFramesOk

`func (o *CliV1Usage) GetStackFramesOk() (*[]string, bool)`

GetStackFramesOk returns a tuple with the StackFrames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStackFrames

`func (o *CliV1Usage) SetStackFrames(v []string)`

SetStackFrames sets StackFrames field to given value.

### HasStackFrames

`func (o *CliV1Usage) HasStackFrames() bool`

HasStackFrames returns a boolean if a field has been set.

### GetAgentEnvVars

`func (o *CliV1Usage) GetAgentEnvVars() []string`

GetAgentEnvVars returns the AgentEnvVars field if non-nil, zero value otherwise.

### GetAgentEnvVarsOk

`func (o *CliV1Usage) GetAgentEnvVarsOk() (*[]string, bool)`

GetAgentEnvVarsOk returns a tuple with the AgentEnvVars field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentEnvVars

`func (o *CliV1Usage) SetAgentEnvVars(v []string)`

SetAgentEnvVars sets AgentEnvVars field to given value.

### HasAgentEnvVars

`func (o *CliV1Usage) HasAgentEnvVars() bool`

HasAgentEnvVars returns a boolean if a field has been set.

### GetAgentProc

`func (o *CliV1Usage) GetAgentProc() string`

GetAgentProc returns the AgentProc field if non-nil, zero value otherwise.

### GetAgentProcOk

`func (o *CliV1Usage) GetAgentProcOk() (*string, bool)`

GetAgentProcOk returns a tuple with the AgentProc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentProc

`func (o *CliV1Usage) SetAgentProc(v string)`

SetAgentProc sets AgentProc field to given value.

### HasAgentProc

`func (o *CliV1Usage) HasAgentProc() bool`

HasAgentProc returns a boolean if a field has been set.

### GetAgentArgv

`func (o *CliV1Usage) GetAgentArgv() string`

GetAgentArgv returns the AgentArgv field if non-nil, zero value otherwise.

### GetAgentArgvOk

`func (o *CliV1Usage) GetAgentArgvOk() (*string, bool)`

GetAgentArgvOk returns a tuple with the AgentArgv field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentArgv

`func (o *CliV1Usage) SetAgentArgv(v string)`

SetAgentArgv sets AgentArgv field to given value.

### HasAgentArgv

`func (o *CliV1Usage) HasAgentArgv() bool`

HasAgentArgv returns a boolean if a field has been set.

### GetIdeHost

`func (o *CliV1Usage) GetIdeHost() string`

GetIdeHost returns the IdeHost field if non-nil, zero value otherwise.

### GetIdeHostOk

`func (o *CliV1Usage) GetIdeHostOk() (*string, bool)`

GetIdeHostOk returns a tuple with the IdeHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdeHost

`func (o *CliV1Usage) SetIdeHost(v string)`

SetIdeHost sets IdeHost field to given value.

### HasIdeHost

`func (o *CliV1Usage) HasIdeHost() bool`

HasIdeHost returns a boolean if a field has been set.

### GetInteractive

`func (o *CliV1Usage) GetInteractive() string`

GetInteractive returns the Interactive field if non-nil, zero value otherwise.

### GetInteractiveOk

`func (o *CliV1Usage) GetInteractiveOk() (*string, bool)`

GetInteractiveOk returns a tuple with the Interactive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInteractive

`func (o *CliV1Usage) SetInteractive(v string)`

SetInteractive sets Interactive field to given value.

### HasInteractive

`func (o *CliV1Usage) HasInteractive() bool`

HasInteractive returns a boolean if a field has been set.

### GetChainShape

`func (o *CliV1Usage) GetChainShape() string`

GetChainShape returns the ChainShape field if non-nil, zero value otherwise.

### GetChainShapeOk

`func (o *CliV1Usage) GetChainShapeOk() (*string, bool)`

GetChainShapeOk returns a tuple with the ChainShape field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChainShape

`func (o *CliV1Usage) SetChainShape(v string)`

SetChainShape sets ChainShape field to given value.

### HasChainShape

`func (o *CliV1Usage) HasChainShape() bool`

HasChainShape returns a boolean if a field has been set.

### GetCmdWrappers

`func (o *CliV1Usage) GetCmdWrappers() []string`

GetCmdWrappers returns the CmdWrappers field if non-nil, zero value otherwise.

### GetCmdWrappersOk

`func (o *CliV1Usage) GetCmdWrappersOk() (*[]string, bool)`

GetCmdWrappersOk returns a tuple with the CmdWrappers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCmdWrappers

`func (o *CliV1Usage) SetCmdWrappers(v []string)`

SetCmdWrappers sets CmdWrappers field to given value.

### HasCmdWrappers

`func (o *CliV1Usage) HasCmdWrappers() bool`

HasCmdWrappers returns a boolean if a field has been set.

### GetCiProviders

`func (o *CliV1Usage) GetCiProviders() []string`

GetCiProviders returns the CiProviders field if non-nil, zero value otherwise.

### GetCiProvidersOk

`func (o *CliV1Usage) GetCiProvidersOk() (*[]string, bool)`

GetCiProvidersOk returns a tuple with the CiProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCiProviders

`func (o *CliV1Usage) SetCiProviders(v []string)`

SetCiProviders sets CiProviders field to given value.

### HasCiProviders

`func (o *CliV1Usage) HasCiProviders() bool`

HasCiProviders returns a boolean if a field has been set.

### GetAgentTables

`func (o *CliV1Usage) GetAgentTables() string`

GetAgentTables returns the AgentTables field if non-nil, zero value otherwise.

### GetAgentTablesOk

`func (o *CliV1Usage) GetAgentTablesOk() (*string, bool)`

GetAgentTablesOk returns a tuple with the AgentTables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentTables

`func (o *CliV1Usage) SetAgentTables(v string)`

SetAgentTables sets AgentTables field to given value.

### HasAgentTables

`func (o *CliV1Usage) HasAgentTables() bool`

HasAgentTables returns a boolean if a field has been set.

### GetRetryCount

`func (o *CliV1Usage) GetRetryCount() int32`

GetRetryCount returns the RetryCount field if non-nil, zero value otherwise.

### GetRetryCountOk

`func (o *CliV1Usage) GetRetryCountOk() (*int32, bool)`

GetRetryCountOk returns a tuple with the RetryCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryCount

`func (o *CliV1Usage) SetRetryCount(v int32)`

SetRetryCount sets RetryCount field to given value.

### HasRetryCount

`func (o *CliV1Usage) HasRetryCount() bool`

HasRetryCount returns a boolean if a field has been set.

### GetRetriesExhausted

`func (o *CliV1Usage) GetRetriesExhausted() bool`

GetRetriesExhausted returns the RetriesExhausted field if non-nil, zero value otherwise.

### GetRetriesExhaustedOk

`func (o *CliV1Usage) GetRetriesExhaustedOk() (*bool, bool)`

GetRetriesExhaustedOk returns a tuple with the RetriesExhausted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetriesExhausted

`func (o *CliV1Usage) SetRetriesExhausted(v bool)`

SetRetriesExhausted sets RetriesExhausted field to given value.

### HasRetriesExhausted

`func (o *CliV1Usage) HasRetriesExhausted() bool`

HasRetriesExhausted returns a boolean if a field has been set.

### GetRetryAfterTooLong

`func (o *CliV1Usage) GetRetryAfterTooLong() bool`

GetRetryAfterTooLong returns the RetryAfterTooLong field if non-nil, zero value otherwise.

### GetRetryAfterTooLongOk

`func (o *CliV1Usage) GetRetryAfterTooLongOk() (*bool, bool)`

GetRetryAfterTooLongOk returns a tuple with the RetryAfterTooLong field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryAfterTooLong

`func (o *CliV1Usage) SetRetryAfterTooLong(v bool)`

SetRetryAfterTooLong sets RetryAfterTooLong field to given value.

### HasRetryAfterTooLong

`func (o *CliV1Usage) HasRetryAfterTooLong() bool`

HasRetryAfterTooLong returns a boolean if a field has been set.

### GetRetryStatusCode

`func (o *CliV1Usage) GetRetryStatusCode() int32`

GetRetryStatusCode returns the RetryStatusCode field if non-nil, zero value otherwise.

### GetRetryStatusCodeOk

`func (o *CliV1Usage) GetRetryStatusCodeOk() (*int32, bool)`

GetRetryStatusCodeOk returns a tuple with the RetryStatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryStatusCode

`func (o *CliV1Usage) SetRetryStatusCode(v int32)`

SetRetryStatusCode sets RetryStatusCode field to given value.

### HasRetryStatusCode

`func (o *CliV1Usage) HasRetryStatusCode() bool`

HasRetryStatusCode returns a boolean if a field has been set.

### GetRetryEndpoint

`func (o *CliV1Usage) GetRetryEndpoint() string`

GetRetryEndpoint returns the RetryEndpoint field if non-nil, zero value otherwise.

### GetRetryEndpointOk

`func (o *CliV1Usage) GetRetryEndpointOk() (*string, bool)`

GetRetryEndpointOk returns a tuple with the RetryEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryEndpoint

`func (o *CliV1Usage) SetRetryEndpoint(v string)`

SetRetryEndpoint sets RetryEndpoint field to given value.

### HasRetryEndpoint

`func (o *CliV1Usage) HasRetryEndpoint() bool`

HasRetryEndpoint returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


