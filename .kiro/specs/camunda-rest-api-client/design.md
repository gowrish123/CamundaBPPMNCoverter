# Design Document: Camunda REST API Client

## Overview

This document describes the technical design for a Java client library that integrates with the Camunda 8 Orchestration Cluster REST API (v2). The library provides a type-safe, fluent Java abstraction over the full Camunda REST surface: topology, user management, process deployment, process instance lifecycle, user task orchestration, job worker operations, variable management, incident resolution, and message publishing.

The library targets Java 11+ and is packaged as a standard Maven artifact. It uses the built-in `java.net.http.HttpClient` (zero extra dependencies for HTTP) and Jackson for JSON serialization. Authentication supports three modes: no-auth (local dev), HTTP Basic, and OAuth2/OIDC client-credentials flow with automatic token refresh.

### Key Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| HTTP client | `java.net.http.HttpClient` (Java 11) | Zero additional dependency; supports HTTP/1.1 and HTTP/2; sufficient for synchronous REST calls |
| JSON library | Jackson `jackson-databind` 2.17.x | Industry standard; rich annotation support; `@JsonIgnoreProperties(ignoreUnknown=true)` handles unknown fields; ISO-8601 via `JavaTimeModule` |
| Auth | `AuthProvider` strategy pattern | Decouples auth logic from HTTP execution; easy to swap or extend |
| Error model | RFC 9457 `ProblemDetail` POJO | Camunda 8 returns `application/problem+json`; structured parsing with raw-body fallback |
| PBT library | jqwik 1.9.x on JUnit 5 | Native JUnit 5 integration; rich arbitraries; no separate test runner needed |
| Build tool | Maven (primary) with Gradle compatibility | Matches existing project structure |


## Architecture

### High-Level Component Diagram

```mermaid
graph TD
    App["Application Code"] --> CC["CamundaClient\n(facade)"]

    CC --> UT["UserTaskService"]
    CC --> PI["ProcessInstanceService"]
    CC --> JW["JobWorkerService"]
    CC --> VM["VariableService"]
    CC --> IM["IncidentService"]
    CC --> DP["DeploymentService"]
    CC --> UM["UserService"]
    CC --> MS["MessageService"]
    CC --> TP["TopologyService"]

    UT --> HA["HttpAdapter"]
    PI --> HA
    JW --> HA
    VM --> HA
    IM --> HA
    DP --> HA
    UM --> HA
    MS --> HA
    TP --> HA

    HA --> AP["AuthProvider\n(interface)"]
    HA --> JM["JacksonMapper\n(serialization)"]
    HA --> HC["java.net.http.HttpClient"]

    AP --> NA["NoAuthProvider"]
    AP --> BA["BasicAuthProvider"]
    AP --> OA["OAuth2AuthProvider"]

    OA --> TE["Token Endpoint\n(external)"]
    HC --> CA["Camunda API\n(external)"]

    style App fill:#e8f4f8
    style CA fill:#fff3cd
    style TE fill:#fff3cd
```

### Request/Response Flow

```mermaid
sequenceDiagram
    participant App
    participant CamundaClient
    participant HttpAdapter
    participant AuthProvider
    participant HttpClient
    participant CamundaAPI

    App->>CamundaClient: createProcessInstance(request)
    CamundaClient->>CamundaClient: validate(request)
    CamundaClient->>HttpAdapter: post("/v2/process-instances", request, ProcessInstanceResponse.class)
    HttpAdapter->>AuthProvider: getAuthorizationHeader()
    AuthProvider-->>HttpAdapter: "Bearer eyJ..."
    HttpAdapter->>HttpAdapter: serialize(request) → JSON
    HttpAdapter->>HttpClient: send(HttpRequest)
    HttpClient->>CamundaAPI: POST /v2/process-instances
    CamundaAPI-->>HttpClient: 200 OK { processInstanceKey: 123 }
    HttpClient-->>HttpAdapter: HttpResponse<String>
    HttpAdapter->>HttpAdapter: checkStatus(response)
    HttpAdapter->>HttpAdapter: deserialize(body) → ProcessInstanceResponse
    HttpAdapter-->>CamundaClient: ApiResponse<ProcessInstanceResponse>
    CamundaClient-->>App: ApiResponse<ProcessInstanceResponse>
```


## Components and Interfaces

### Package Structure

```
com.camunda.client/
├── CamundaClient.java                    # Public facade — entry point for all API calls
├── CamundaClientConfig.java              # Immutable configuration (builder pattern)
│
├── auth/
│   ├── AuthProvider.java                 # Interface: String getAuthorizationHeader()
│   ├── NoAuthProvider.java               # Returns null (no Authorization header)
│   ├── BasicAuthProvider.java            # Returns "Basic <base64(user:pass)>"
│   └── OAuth2AuthProvider.java           # Returns "Bearer <token>"; handles refresh
│
├── http/
│   ├── HttpAdapter.java                  # Executes HTTP calls; owns HttpClient instance
│   └── JacksonMapper.java                # Wraps ObjectMapper; serialize/deserialize helpers
│
├── model/
│   ├── common/
│   │   ├── ApiResponse.java              # Generic wrapper: T body + int statusCode
│   │   ├── ApiException.java             # RuntimeException with RFC 9457 fields
│   │   ├── ProblemDetail.java            # RFC 9457 POJO: type, title, status, detail, instance
│   │   └── SearchResponse.java           # Generic paginated result: List<T> items + page metadata
│   │
│   ├── topology/
│   │   ├── TopologyResponse.java
│   │   ├── BrokerInfo.java
│   │   └── PartitionInfo.java
│   │
│   ├── user/
│   │   └── CreateUserRequest.java
│   │
│   ├── deployment/
│   │   ├── DeploymentRequest.java
│   │   ├── DeploymentResource.java
│   │   └── DeploymentResponse.java
│   │
│   ├── processinstance/
│   │   ├── CreateProcessInstanceRequest.java
│   │   ├── ProcessInstanceResponse.java
│   │   └── ProcessInstanceSearchRequest.java
│   │
│   ├── usertask/
│   │   ├── UserTaskResponse.java
│   │   ├── UserTaskSearchRequest.java
│   │   ├── AssignUserTaskRequest.java
│   │   ├── CompleteUserTaskRequest.java
│   │   └── UpdateUserTaskRequest.java
│   │
│   ├── job/
│   │   ├── ActivateJobsRequest.java
│   │   ├── ActivateJobsResponse.java
│   │   ├── ActivatedJob.java
│   │   ├── CompleteJobRequest.java
│   │   ├── FailJobRequest.java
│   │   ├── ThrowJobErrorRequest.java
│   │   └── UpdateJobTimeoutRequest.java
│   │
│   ├── variable/
│   │   ├── VariableResponse.java
│   │   └── VariableSearchRequest.java
│   │
│   ├── incident/
│   │   ├── IncidentResponse.java
│   │   └── IncidentSearchRequest.java
│   │
│   └── message/
│       ├── PublishMessageRequest.java
│       ├── PublishMessageResponse.java
│       ├── CorrelateMessageRequest.java
│       └── CorrelateMessageResponse.java
│
└── service/
    ├── TopologyService.java
    ├── UserService.java
    ├── DeploymentService.java
    ├── ProcessInstanceService.java
    ├── UserTaskService.java
    ├── JobWorkerService.java
    ├── VariableService.java
    ├── IncidentService.java
    └── MessageService.java
```


### Core Class Interfaces

#### `CamundaClientConfig`

```java
public final class CamundaClientConfig {
    private final String baseUrl;           // required; validated non-null/non-blank
    private final AuthProvider authProvider; // required
    private final Duration connectTimeout;  // optional; default 10s; range [1ms, 300_000ms]
    private final Duration readTimeout;     // optional; default 30s; range [1ms, 300_000ms]

    // Builder pattern — no public constructor
    public static Builder builder() { ... }

    public static final class Builder {
        public Builder baseUrl(String baseUrl) { ... }
        public Builder noAuth() { ... }
        public Builder basicAuth(String username, String password) { ... }
        public Builder oauth2(String tokenEndpoint, String clientId, String clientSecret) { ... }
        public Builder connectTimeout(Duration timeout) { ... }
        public Builder readTimeout(Duration timeout) { ... }
        public CamundaClientConfig build() { ... } // validates all fields
    }
}
```

#### `CamundaClient`

```java
public final class CamundaClient implements Closeable {
    // Constructed from CamundaClientConfig
    public CamundaClient(CamundaClientConfig config) { ... }

    // Topology
    public ApiResponse<TopologyResponse> getTopology() throws ApiException { ... }

    // Users
    public ApiResponse<Void> createUser(CreateUserRequest request) throws ApiException { ... }

    // Deployments
    public ApiResponse<DeploymentResponse> createDeployment(DeploymentRequest request) throws ApiException { ... }

    // Process Instances
    public ApiResponse<ProcessInstanceResponse> createProcessInstance(CreateProcessInstanceRequest request) throws ApiException { ... }
    public ApiResponse<Void> cancelProcessInstance(long processInstanceKey) throws ApiException { ... }
    public ApiResponse<ProcessInstanceResponse> getProcessInstance(long processInstanceKey) throws ApiException { ... }
    public ApiResponse<SearchResponse<ProcessInstanceResponse>> searchProcessInstances(ProcessInstanceSearchRequest request) throws ApiException { ... }

    // User Tasks
    public ApiResponse<SearchResponse<UserTaskResponse>> searchUserTasks(UserTaskSearchRequest request) throws ApiException { ... }
    public ApiResponse<UserTaskResponse> getUserTask(long userTaskKey) throws ApiException { ... }
    public ApiResponse<Void> assignUserTask(long userTaskKey, AssignUserTaskRequest request) throws ApiException { ... }
    public ApiResponse<Void> completeUserTask(long userTaskKey, CompleteUserTaskRequest request) throws ApiException { ... }
    public ApiResponse<Void> unassignUserTask(long userTaskKey) throws ApiException { ... }
    public ApiResponse<Void> updateUserTask(long userTaskKey, UpdateUserTaskRequest request) throws ApiException { ... }

    // Jobs
    public ApiResponse<ActivateJobsResponse> activateJobs(ActivateJobsRequest request) throws ApiException { ... }
    public ApiResponse<Void> completeJob(long jobKey, CompleteJobRequest request) throws ApiException { ... }
    public ApiResponse<Void> failJob(long jobKey, FailJobRequest request) throws ApiException { ... }
    public ApiResponse<Void> throwJobError(long jobKey, ThrowJobErrorRequest request) throws ApiException { ... }
    public ApiResponse<Void> updateJobTimeout(long jobKey, UpdateJobTimeoutRequest request) throws ApiException { ... }

    // Variables
    public ApiResponse<VariableResponse> getVariable(long variableKey) throws ApiException { ... }
    public ApiResponse<SearchResponse<VariableResponse>> searchVariables(VariableSearchRequest request) throws ApiException { ... }
    public ApiResponse<Void> updateProcessInstanceVariables(long processInstanceKey, Map<String, Object> variables) throws ApiException { ... }

    // Incidents
    public ApiResponse<IncidentResponse> getIncident(long incidentKey) throws ApiException { ... }
    public ApiResponse<SearchResponse<IncidentResponse>> searchIncidents(IncidentSearchRequest request) throws ApiException { ... }
    public ApiResponse<Void> resolveIncident(long incidentKey) throws ApiException { ... }

    // Messages
    public ApiResponse<PublishMessageResponse> publishMessage(PublishMessageRequest request) throws ApiException { ... }
    public ApiResponse<CorrelateMessageResponse> correlateMessage(CorrelateMessageRequest request) throws ApiException { ... }

    @Override
    public void close() { ... } // releases HttpClient resources
}
```

#### `HttpAdapter`

```java
public final class HttpAdapter {
    private final HttpClient httpClient;
    private final AuthProvider authProvider;
    private final JacksonMapper mapper;
    private final String baseUrl;

    // Generic HTTP methods used by all services
    public <T> ApiResponse<T> get(String path, Class<T> responseType) { ... }
    public <T> ApiResponse<T> post(String path, Object body, Class<T> responseType) { ... }
    public <T> ApiResponse<T> postMultipart(String path, List<DeploymentResource> resources, Class<T> responseType) { ... }
    public ApiResponse<Void> delete(String path) { ... }
    public ApiResponse<Void> patch(String path, Object body) { ... }
    public ApiResponse<Void> put(String path, Object body) { ... }

    // Internal: builds HttpRequest with auth + content-type headers
    private HttpRequest buildRequest(String method, String url, String jsonBody) { ... }
    // Internal: checks status code; throws ApiException on non-2xx
    private void checkStatus(HttpResponse<String> response) { ... }
    // Internal: parses RFC 9457 body or falls back to raw body
    private ApiException toApiException(int status, String body) { ... }
}
```

#### `AuthProvider`

```java
public interface AuthProvider {
    /**
     * Returns the value of the Authorization header, or null if no auth is needed.
     * Implementations must be thread-safe.
     */
    String getAuthorizationHeader();
}
```

#### `ApiResponse<T>`

```java
public final class ApiResponse<T> {
    private final T body;           // null for Void responses (204 No Content)
    private final int statusCode;   // HTTP status code

    public T getBody() { return body; }
    public int getStatusCode() { return statusCode; }
}
```

#### `ApiException`

```java
public final class ApiException extends RuntimeException {
    private final int statusCode;
    private final String type;      // RFC 9457 "type" URI; null if not available
    private final String title;     // RFC 9457 "title"; null if not available
    private final String detail;    // RFC 9457 "detail" or raw body
    private final String instance;  // RFC 9457 "instance"; null if not available

    // Constructors for RFC 9457 parsed errors, raw body errors, and wrapped exceptions
    public ApiException(int statusCode, ProblemDetail problem) { ... }
    public ApiException(int statusCode, String rawDetail) { ... }
    public ApiException(String message, Throwable cause) { ... }

    public int getStatusCode() { return statusCode; }
    public String getType() { return type; }
    public String getTitle() { return title; }
    public String getDetail() { return detail; }
    public String getInstance() { return instance; }
}
```


## Data Models

### Common Models

```java
// Generic paginated search result
public final class SearchResponse<T> {
    private List<T> items;
    private long total;
    private int page;
    private int pageSize;
}

// RFC 9457 Problem Detail — used internally by HttpAdapter
public final class ProblemDetail {
    private String type;
    private String title;
    private Integer status;
    private String detail;
    private String instance;
}
```

### Topology Models

```java
public final class TopologyResponse {
    private List<BrokerInfo> brokers;
    private String gatewayVersion;
    private int clusterSize;
    private int partitionsCount;
    private int replicationFactor;
}

public final class BrokerInfo {
    private int nodeId;
    private String host;
    private int port;
    private String version;
    private List<PartitionInfo> partitions;
}

public final class PartitionInfo {
    private int partitionId;
    private String role;   // "LEADER" | "FOLLOWER" | "INACTIVE"
    private String health; // "HEALTHY" | "UNHEALTHY" | "DEAD"
}
```

### User Models

```java
public final class CreateUserRequest {
    @JsonProperty("username") private String username;  // required, non-blank
    @JsonProperty("password") private String password;  // required, non-blank
    @JsonProperty("name")     private String name;      // required, non-null
    @JsonProperty("email")    private String email;     // required, non-blank
}
```

### Deployment Models

```java
public final class DeploymentResource {
    private String resourceName;   // e.g. "process.bpmn"
    private byte[] resourceContent; // raw file bytes; max 4 MB
}

public final class DeploymentRequest {
    private List<DeploymentResource> resources; // at least 1 required
    private String tenantId;                    // optional
}

public final class DeploymentResponse {
    private long deploymentKey;
    private List<ProcessDefinitionSummary> deployments;
    private String tenantId;
}

public final class ProcessDefinitionSummary {
    private long processDefinitionKey;
    private String bpmnProcessId;
    private int version;
    private String resourceName;
    private String tenantId;
}
```

### Process Instance Models

```java
public final class CreateProcessInstanceRequest {
    private long processDefinitionKey;  // use 0 if specifying by bpmnProcessId
    private String bpmnProcessId;       // use null if specifying by key
    private int version;                // -1 = latest
    private Map<String, Object> variables;
    private String tenantId;
}

public final class ProcessInstanceResponse {
    private long processInstanceKey;
    private long processDefinitionKey;
    private String bpmnProcessId;
    private int processDefinitionVersion;
    private String state;   // "ACTIVE" | "COMPLETED" | "CANCELED"
    private String tenantId;
    private OffsetDateTime startDate;
    private OffsetDateTime endDate;
}

public final class ProcessInstanceSearchRequest {
    private ProcessInstanceFilter filter;
    private PageRequest page;
    private List<SortField> sort;
}
```

### User Task Models

```java
public final class UserTaskResponse {
    private long userTaskKey;
    private String elementId;
    private String bpmnProcessId;
    private long processInstanceKey;
    private String assignee;
    private String state;           // "CREATED" | "COMPLETED" | "CANCELED"
    private List<String> candidateGroups;
    private List<String> candidateUsers;
    private OffsetDateTime creationDate;
    private OffsetDateTime completionDate;
    private OffsetDateTime dueDate;
    private OffsetDateTime followUpDate;
    private Map<String, Object> variables;
    private String tenantId;
}

public final class AssignUserTaskRequest {
    private String assignee;
    private boolean allowOverride;
}

public final class CompleteUserTaskRequest {
    private Map<String, Object> variables; // empty map if not provided
}

public final class UpdateUserTaskRequest {
    private OffsetDateTime dueDate;
    private OffsetDateTime followUpDate;
    private List<String> candidateGroups;
    private List<String> candidateUsers;
    private List<String> changeset; // fields to update
}
```

### Job Models

```java
public final class ActivateJobsRequest {
    private String type;            // required, non-blank
    private String worker;          // required, non-blank
    private int maxJobsToActivate;  // required, >= 1
    private long timeout;           // job lock timeout in ms
    private List<String> fetchVariable;
    private long requestTimeout;    // long-poll timeout in ms
    private String tenantId;
}

public final class ActivateJobsResponse {
    private List<ActivatedJob> jobs;
}

public final class ActivatedJob {
    private long jobKey;
    private String type;
    private long processInstanceKey;
    private String bpmnProcessId;
    private int processDefinitionVersion;
    private long processDefinitionKey;
    private String elementId;
    private long elementInstanceKey;
    private Map<String, String> customHeaders;
    private String worker;
    private int retries;
    private long deadline;
    private Map<String, Object> variables;
    private String tenantId;
}

public final class CompleteJobRequest {
    private Map<String, Object> variables;
}

public final class FailJobRequest {
    private int remainingRetries;   // >= 0
    private String errorMessage;
    private long retryBackOff;      // ms; >= 0; optional
    private Map<String, Object> variables;
}

public final class ThrowJobErrorRequest {
    private String errorCode;
    private String errorMessage;
    private Map<String, Object> variables;
}

public final class UpdateJobTimeoutRequest {
    private long timeout; // new timeout in ms
}
```

### Variable Models

```java
public final class VariableResponse {
    private long variableKey;
    private String name;
    private String value;           // raw JSON string — type preserved
    private long scopeKey;
    private long processInstanceKey;
    private boolean isTruncated;
    private String tenantId;
}

public final class VariableSearchRequest {
    private VariableFilter filter;
    private PageRequest page;
    private List<SortField> sort;
}
```

### Incident Models

```java
public final class IncidentResponse {
    private long incidentKey;
    private String type;            // e.g. "UNHANDLED_ERROR_EVENT"
    private String errorMessage;
    private long processInstanceKey;
    private long elementInstanceKey;
    private String elementId;
    private long jobKey;
    private String state;           // "ACTIVE" | "RESOLVED"
    private String tenantId;
    private OffsetDateTime creationTime;
}

public final class IncidentSearchRequest {
    private IncidentFilter filter;
    private PageRequest page;
    private List<SortField> sort;
}
```

### Message Models

```java
public final class PublishMessageRequest {
    private String messageName;     // required, non-blank, max 255 chars
    private String correlationKey;  // optional for publish
    private Map<String, Object> variables;
    private long timeToLive;        // ms; 0 = default
    private String messageId;       // optional deduplication key
    private String tenantId;
}

public final class PublishMessageResponse {
    private long messageKey;
    private String tenantId;
}

public final class CorrelateMessageRequest {
    private String messageName;     // required, non-blank
    private String correlationKey;  // required, non-blank
    private Map<String, Object> variables;
    private String tenantId;
}

public final class CorrelateMessageResponse {
    private long processInstanceKey;
    private String tenantId;
}
```

### Shared Search Support Models

```java
public final class PageRequest {
    private int from;   // offset
    private int limit;  // page size
}

public final class SortField {
    private String field;
    private String order; // "ASC" | "DESC"
}
```


## JSON Serialization Strategy

### Jackson Configuration

The `JacksonMapper` class wraps a singleton `ObjectMapper` configured as follows:

```java
ObjectMapper mapper = new ObjectMapper()
    .registerModule(new JavaTimeModule())           // ISO-8601 OffsetDateTime support
    .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
    .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false) // Req 12.4
    .configure(DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES, false) // Req 12.5
    .setSerializationInclusion(JsonInclude.Include.ALWAYS); // include null fields
```

### Field Naming

All model classes use camelCase field names matching the Camunda v2 API contract. No `PropertyNamingStrategy` override is needed since Java camelCase already matches the API. Explicit `@JsonProperty` annotations are used on fields where the Java name might differ from the JSON key (e.g., `isTruncated` → `"truncated"`).

### Variable Value Preservation

`VariableResponse.value` is declared as `String` and annotated with `@JsonRawValue` on serialization and a custom `@JsonDeserialize(using = RawJsonDeserializer.class)` on deserialization. The `RawJsonDeserializer` reads the JSON token tree and writes it back as a compact string, preserving the original JSON type without conversion.

```java
public class RawJsonDeserializer extends JsonDeserializer<String> {
    @Override
    public String deserialize(JsonParser p, DeserializationContext ctx) throws IOException {
        JsonNode node = p.getCodec().readTree(p);
        return node.toString(); // compact JSON string
    }
}
```

### Multipart Deployment

The `POST /v2/deployments` endpoint accepts `multipart/form-data`. `HttpAdapter.postMultipart()` builds the multipart body manually using `HttpRequest.BodyPublishers` with a boundary string, attaching each `DeploymentResource` as a named part with `Content-Type: application/octet-stream`.

### Date/Time Handling

All date/time fields use `java.time.OffsetDateTime`. Jackson's `JavaTimeModule` serializes them as ISO-8601 strings (e.g., `"2024-01-15T10:30:00Z"`). Deserialization is lenient and accepts both `Z` and `+00:00` offset formats.


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

Before listing properties, redundancy is eliminated:

- Properties for "Content-Type header on POST/PUT/PATCH" (12.7) and "Accept header on all requests" (12.8) are combined into a single header-invariant property since both test the same mechanism (header injection in `HttpAdapter`).
- Properties for "null/blank username throws" (1.2), "null/blank basic auth credentials throw" (1.4), "null/blank message name throws" (10.3), and "null/blank correlation key throws" (10.4) are all instances of the same input-validation pattern. They are kept separate because they test different fields and different code paths.
- The round-trip property (12.3) subsumes the camelCase serialization property (12.1) and the camelCase deserialization property (12.2) — if round-trip equality holds, both serialization and deserialization are correct. Properties 12.1 and 12.2 are merged into 12.3.
- The timeout range properties (1.9 and 1.10) are structurally identical; they are kept separate because they test different configuration fields.

---

### Property 1: Base URL Validation Rejects Blank Inputs

*For any* string that is null, empty, or composed entirely of whitespace characters, constructing a `CamundaClientConfig` with that value as the base URL SHALL throw an `IllegalArgumentException`.

**Validates: Requirements 1.2**

---

### Property 2: Basic Auth Header Encoding

*For any* non-blank username and non-blank password, the `BasicAuthProvider` SHALL produce an `Authorization` header value equal to `"Basic " + Base64.getEncoder().encodeToString((username + ":" + password).getBytes(StandardCharsets.UTF_8))`.

**Validates: Requirements 1.3**

---

### Property 3: Basic Auth Rejects Blank Credentials

*For any* string that is null, empty, or composed entirely of whitespace, using it as the username or password in basic auth mode SHALL throw an `IllegalArgumentException` during `CamundaClientConfig` construction.

**Validates: Requirements 1.4**

---

### Property 4: OAuth2 Token Refresh Within Expiry Window

*For any* token with an expiry time, the `OAuth2AuthProvider` SHALL request a new token when the remaining lifetime is 30 seconds or less, and SHALL reuse the existing token when the remaining lifetime exceeds 30 seconds.

**Validates: Requirements 1.5**

---

### Property 5: OAuth2 Non-2xx Token Endpoint Throws ApiException

*For any* non-2xx HTTP status code returned by the token endpoint, the `OAuth2AuthProvider` SHALL throw an `ApiException` whose `statusCode` equals the returned status code.

**Validates: Requirements 1.6**

---

### Property 6: Connect and Read Timeout Range Validation

*For any* duration value in milliseconds, configuring a connect timeout or read timeout SHALL succeed when the value is in [1, 300000] and SHALL throw an `IllegalArgumentException` when the value is outside that range (i.e., less than 1 or greater than 300000).

**Validates: Requirements 1.9, 1.10**

---

### Property 7: CreateUserRequest Input Validation

*For any* `CreateUserRequest` where the username, password, or email is null or blank, or the name is null, calling `createUser()` SHALL throw an `IllegalArgumentException` before any HTTP request is sent.

**Validates: Requirements 3.3, 3.4, 3.5, 3.6**

---

### Property 8: CreateUserRequest JSON Serialization

*For any* `CreateUserRequest` with valid field values, serializing it to JSON SHALL produce a JSON object containing exactly the keys `"username"`, `"password"`, `"name"`, and `"email"` with values equal to the corresponding Java fields.

**Validates: Requirements 3.7**

---

### Property 9: Deployment Resource Size Limit

*For any* `DeploymentResource` whose `resourceContent` byte array length exceeds 4,194,304 bytes (4 MB), calling `createDeployment()` SHALL throw an `IllegalArgumentException` before any HTTP request is sent.

**Validates: Requirements 4.2**

---

### Property 10: Job Activation Count Validation

*For any* integer value less than 1 (including 0 and all negative integers) used as `maxJobsToActivate` in `ActivateJobsRequest`, calling `activateJobs()` SHALL throw an `IllegalArgumentException` before any HTTP request is sent.

**Validates: Requirements 7.2**

---

### Property 11: Variable Value Raw JSON Preservation

*For any* JSON response containing a variable value of any JSON type (string, number, boolean, object, array, or null), deserializing the response into `VariableResponse` SHALL set the `value` field to the compact JSON string representation of that value, preserving the original type without conversion.

**Validates: Requirements 8.7**

---

### Property 12: Message Name Validation

*For any* string that is null, empty, or composed entirely of whitespace, using it as the `messageName` in `PublishMessageRequest` or `CorrelateMessageRequest` SHALL throw an `IllegalArgumentException` before any HTTP request is sent.

**Validates: Requirements 10.3**

---

### Property 13: Correlation Key Validation

*For any* string that is null, empty, or composed entirely of whitespace, using it as the `correlationKey` in `CorrelateMessageRequest` SHALL throw an `IllegalArgumentException` before any HTTP request is sent.

**Validates: Requirements 10.4**

---

### Property 14: Non-2xx Response with Valid RFC 9457 Body Produces Structured ApiException

*For any* non-2xx HTTP status code and any valid RFC 9457 JSON payload (containing `type`, `title`, `status`, `detail`, and `instance` fields), the `HttpAdapter` SHALL throw an `ApiException` whose `statusCode`, `type`, `title`, `detail`, and `instance` fields exactly match the values in the response payload.

**Validates: Requirements 11.1**

---

### Property 15: Non-2xx Response with Non-JSON Body Produces Raw-Detail ApiException

*For any* non-2xx HTTP status code and any response body that is not a valid RFC 9457 JSON object, the `HttpAdapter` SHALL throw an `ApiException` whose `detail` equals the raw response body string and whose `type`, `title`, and `instance` are null.

**Validates: Requirements 11.2**

---

### Property 16: Serialization Round-Trip Equality

*For any* valid request or response model object (including null fields and empty collections), serializing it to JSON with `JacksonMapper` and then deserializing the resulting JSON back into the same Java type SHALL produce an object that is field-by-field equal to the original.

**Validates: Requirements 12.1, 12.2, 12.3**

---

### Property 17: Unknown JSON Fields Are Ignored

*For any* JSON object that contains one or more fields not present in the target Java model class, deserializing it with `JacksonMapper` SHALL succeed without throwing an exception, and all known fields SHALL be populated correctly.

**Validates: Requirements 12.4**

---

### Property 18: Absent JSON Fields Map to Null

*For any* JSON object that omits one or more optional fields present in the target Java model class, deserializing it with `JacksonMapper` SHALL set the corresponding Java fields to null rather than throwing an exception.

**Validates: Requirements 12.5**

---

### Property 19: ISO-8601 Date/Time Round-Trip

*For any* `OffsetDateTime` value, serializing it with `JacksonMapper` SHALL produce an ISO-8601 formatted string, and deserializing that string back SHALL produce an `OffsetDateTime` that represents the same instant in time.

**Validates: Requirements 12.6**

---

### Property 20: Required HTTP Headers on All Requests

*For any* HTTP request sent by `HttpAdapter` — regardless of method (GET, POST, PUT, PATCH, DELETE) or endpoint — the request SHALL include the header `Accept: application/json`; and for POST, PUT, and PATCH requests, the request SHALL additionally include `Content-Type: application/json`.

**Validates: Requirements 12.7, 12.8**


## Error Handling

### Error Handling Flow

```mermaid
flowchart TD
    A[HttpAdapter receives HttpResponse] --> B{statusCode >= 200\nand < 300?}
    B -- Yes --> C[Deserialize body into T\nReturn ApiResponse]
    B -- No --> D[Read response body as String]
    D --> E{Body is valid\nRFC 9457 JSON?}
    E -- Yes --> F[Parse ProblemDetail\ntype, title, status, detail, instance]
    E -- No --> G[Use raw body as detail\ntype/title/instance = null]
    F --> H[Throw ApiException\nwith ProblemDetail fields]
    G --> H
    C --> I{Deserialization\nsucceeds?}
    I -- Yes --> J[Return ApiResponse to caller]
    I -- No --> K[Throw ApiException\nmessage contains 'deserialization failed'\nand target class name]
```

### Network Error Handling

`HttpAdapter` wraps all `HttpClient.send()` calls in a try-catch:

- `java.net.http.HttpTimeoutException` → `ApiException` with message containing `"timed out"` and the original exception as `cause`
- `java.io.IOException` → `ApiException` with message containing the IO error description and the original exception as `cause`
- `InterruptedException` → thread interrupt flag is restored; `ApiException` is thrown

### RFC 9457 Detection

The `HttpAdapter` attempts to parse a non-2xx response body as RFC 9457 by:
1. Checking that the body is non-null and non-empty
2. Attempting `objectMapper.readValue(body, ProblemDetail.class)`
3. If parsing succeeds and at least one of `type`, `title`, or `detail` is non-null, treating it as a valid RFC 9457 payload
4. Otherwise, using the raw body string as the `detail` field

### 503 Service Unavailable

When the status code is 503, `ApiException` is constructed with a message that includes the word `"retry"` (e.g., `"Service unavailable (503) — retry after backoff"`), satisfying Requirement 11.4 in addition to the general non-2xx handling of Requirement 11.1.

### Validation Errors (Pre-flight)

All input validation (null checks, blank checks, range checks) is performed in `CamundaClient` methods before delegating to `HttpAdapter`. This ensures `IllegalArgumentException` is thrown synchronously without any network I/O, making it easy to distinguish programming errors from API errors.


## Testing Strategy

### Overview

The library uses a dual testing approach:
- **Unit tests** (JUnit 5 + Mockito): verify specific examples, error conditions, and HTTP wiring using a mock HTTP server (WireMock)
- **Property-based tests** (jqwik 1.9.x on JUnit 5): verify universal properties across randomly generated inputs

### Maven Test Dependencies

```xml
<dependencies>
    <!-- JUnit 5 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.11.0</version>
        <scope>test</scope>
    </dependency>
    <!-- jqwik property-based testing -->
    <dependency>
        <groupId>net.jqwik</groupId>
        <artifactId>jqwik</artifactId>
        <version>1.9.3</version>
        <scope>test</scope>
    </dependency>
    <!-- Mockito for mocking -->
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.12.0</version>
        <scope>test</scope>
    </dependency>
    <!-- WireMock for mock HTTP server -->
    <dependency>
        <groupId>com.github.tomakehurst</groupId>
        <artifactId>wiremock-jre8</artifactId>
        <version>3.0.1</version>
        <scope>test</scope>
    </dependency>
    <!-- AssertJ for fluent assertions -->
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <version>3.26.3</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Property-Based Test Structure

Each property-based test uses jqwik's `@Property` annotation with a minimum of 100 tries. Tests are tagged with a comment referencing the design property they validate.

**Tag format:** `// Feature: camunda-rest-api-client, Property {N}: {property_text}`

Example property test structure:

```java
// Feature: camunda-rest-api-client, Property 2: Basic Auth Header Encoding
@Property(tries = 100)
void basicAuthHeaderEncoding(
        @ForAll @StringLength(min = 1, max = 50) @AlphaChars String username,
        @ForAll @StringLength(min = 1, max = 50) @AlphaChars String password) {

    BasicAuthProvider provider = new BasicAuthProvider(username, password);
    String expected = "Basic " + Base64.getEncoder()
        .encodeToString((username + ":" + password).getBytes(StandardCharsets.UTF_8));

    assertThat(provider.getAuthorizationHeader()).isEqualTo(expected);
}
```

```java
// Feature: camunda-rest-api-client, Property 16: Serialization Round-Trip Equality
@Property(tries = 200)
void createUserRequestRoundTrip(
        @ForAll @StringLength(min = 1, max = 100) String username,
        @ForAll @StringLength(min = 1, max = 100) String password,
        @ForAll @StringLength(min = 1, max = 100) String name,
        @ForAll @StringLength(min = 1, max = 100) String email) throws Exception {

    CreateUserRequest original = new CreateUserRequest(username, password, name, email);
    String json = mapper.serialize(original);
    CreateUserRequest deserialized = mapper.deserialize(json, CreateUserRequest.class);

    assertThat(deserialized).usingRecursiveComparison().isEqualTo(original);
}
```

```java
// Feature: camunda-rest-api-client, Property 11: Variable Value Raw JSON Preservation
@Property(tries = 100)
void variableValuePreservesJsonType(@ForAll("jsonValues") String jsonValue) throws Exception {
    String responseJson = """
        {"variableKey": 1, "name": "x", "value": %s, "scopeKey": 2, "processInstanceKey": 3}
        """.formatted(jsonValue);

    VariableResponse response = mapper.deserialize(responseJson, VariableResponse.class);

    // Re-parse both to normalize whitespace before comparing
    JsonNode expected = objectMapper.readTree(jsonValue);
    JsonNode actual = objectMapper.readTree(response.getValue());
    assertThat(actual).isEqualTo(expected);
}

@Provide
Arbitrary<String> jsonValues() {
    return Arbitraries.oneOf(
        Arbitraries.strings().alpha().map(s -> "\"" + s + "\""),  // JSON string
        Arbitraries.longs().map(Object::toString),                  // JSON number
        Arbitraries.of("true", "false"),                            // JSON boolean
        Arbitraries.just("null"),                                   // JSON null
        Arbitraries.just("{\"nested\": 1}"),                        // JSON object
        Arbitraries.just("[1, 2, 3]")                               // JSON array
    );
}
```

### Unit Test Coverage Areas

Unit tests (example-based) cover:

| Area | Test Scenarios |
|---|---|
| Topology | GET /v2/topology success; 401 throws ApiException; 503 throws ApiException with "retry" |
| User creation | POST /v2/users 204 success; 409 conflict throws ApiException |
| Deployment | POST /v2/deployments multipart success; 400 invalid BPMN throws ApiException; empty resources throws IllegalArgumentException |
| Process instances | Create, cancel, get, search — success and 404 cases |
| User tasks | Search, get, assign (with/without override), complete, unassign, update — success and 404/409 cases |
| Jobs | Activate (empty list), complete, fail, throw error, update timeout — success and 404 cases |
| Variables | Get, search, update — success, 404, and empty-map validation cases |
| Incidents | Get, search, resolve — success, 404, and 409 (already resolved) cases |
| Messages | Publish, correlate — success and 404 cases |
| Error handling | Timeout wrapping; deserialization failure; non-JSON error body |
| Auth | NoAuth sends no header; OAuth2 token refresh; OAuth2 token endpoint failure |

### Integration Test Notes

Integration tests against a live Camunda 8 instance (Self-Managed via Docker Compose) are out of scope for the unit test suite but should be run in CI against a dedicated test environment. They verify end-to-end connectivity, OAuth2 token acquisition, and multipart deployment.

